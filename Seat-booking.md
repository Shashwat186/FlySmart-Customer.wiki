## Why the change was required

Two customers booking the **last seat** at the same moment could both get it.

The seat update subtracted seats without checking how many were left:

```sql
UPDATE flight_seats
SET Available_Seats = Available_Seats - ?
WHERE Flight_ID = ? AND Seat_Class_ID = ?
```

Nothing in that statement says "only if there are enough seats". So:

- 1 seat left, 2 customers book at once → both succeed, `Available_Seats` becomes **-1**
- 2 seats left, someone books 5 → succeeds, `Available_Seats` becomes **-3**

Both customers pay and get a confirmation, but there is only one seat on the plane. That's overbooking: one of them is turned away at the airport.

This was happening. The test `updateFlightSeats_doesNotGuardAgainstOverselling` booked 5 Business seats when 2 were left, and the count went to **-3**.

### Why "check first, then subtract" in Java is not enough

The obvious fix is to read the count, check it, then update:

```java
int left = repository.getAvailableSeats(flightId, seatClassId);   // read
if (left >= seats) {                                                // check
    repository.setAvailableSeats(flightId, seatClassId, left - seats); // write
}
```

This still oversells. Between the read and the write, another request can do the same read:

```mermaid
sequenceDiagram
    participant A as Customer A
    participant DB as flight_seats (1 seat left)
    participant B as Customer B

    A->>DB: SELECT Available_Seats
    DB-->>A: 1
    B->>DB: SELECT Available_Seats
    DB-->>B: 1
    Note over A,B: both see 1 seat, both pass the check
    A->>DB: UPDATE ... set to 0
    B->>DB: UPDATE ... set to 0
    Note over DB: 2 bookings, 1 seat
```

This is a **race condition** (a "check-then-act" race). The transaction from the earlier change doesn't stop it. A transaction makes each booking all-or-nothing, but it doesn't stop two bookings from reading the same value at the same time.

The check and the subtraction have to happen as **one** step that nobody can get in between.

---

## How the change was made

### 1. Put the check inside the UPDATE

The seat update now only subtracts if enough seats are left:

```sql
UPDATE flight_seats
SET Available_Seats = Available_Seats - ?
WHERE Flight_ID = ? AND Seat_Class_ID = ? AND Available_Seats >= ?
```

```java
public boolean updateFlightSeats(int flightId, int seatClassId, int numberOfSeats) {
    int rowsUpdated = jdbcClient.sql("UPDATE flight_seats SET Available_Seats = Available_Seats - ? "
            + "WHERE Flight_ID = ? AND Seat_Class_ID = ? AND Available_Seats >= ?")
            .params(numberOfSeats, flightId, seatClassId, numberOfSeats)
            .update();
    return rowsUpdated > 0;
}
```

The method used to return nothing. It now returns whether it worked:

| Seats left | Customer asks for | Rows updated | Result |
|---|---|---|---|
| 10 | 3 | 1 | Seats taken, 7 left |
| 2 | 2 | 1 | Seats taken, 0 left |
| 2 | 5 | **0** | Nothing changed, returns `false` |

### 2. Why one UPDATE is safe when "read, then write" is not

When MySQL (InnoDB) runs an `UPDATE`:

1. It **locks the row** it is about to change.
2. If another transaction already holds that lock, it **waits** until that transaction commits or rolls back.
3. Once it has the lock, it re-reads the **latest** `Available_Seats` and only then checks the `WHERE` condition.

So two customers racing for the last seat are handled one after the other:

```mermaid
sequenceDiagram
    participant A as Customer A
    participant DB as flight_seats (1 seat left)
    participant B as Customer B

    A->>DB: UPDATE ... WHERE Available_Seats >= 1
    Note over DB: A locks the row, 1 >= 1, set to 0
    B->>DB: UPDATE ... WHERE Available_Seats >= 1
    Note over B: waits for A's lock
    A->>DB: COMMIT (lock released)
    Note over DB: B re-reads: 0 >= 1 is false
    DB-->>B: 0 rows updated
    Note over B: sold out
```

Nobody can get in between the check and the subtraction, because they are the same statement and the row is locked while it runs.

### 3. Reject the booking when no row was updated

`BookingCheckoutService.checkout()` now checks the result:

```java
// 4. Take the seats out of the inventory. If someone else took them first, the update changes
// no row; throwing makes Spring roll back steps 1-3, so no booking exists without its seats.
if (!repository.updateFlightSeats(request.flightId(), request.seatClassId(), request.numberOfSeats())) {
    throw new BookingException("Not enough seats left in this class");
}
```

This builds on the transaction change. By step 4, the booking, passengers and payment are already written. Throwing makes Spring roll all of them back, so the customer who loses the race leaves nothing behind. The controller shows the payment-failed page.

| Step | Customer who gets the seat | Customer who loses the race |
|---|---|---|
| 1–3: booking, passengers, payment | written | written |
| 4: seat update | 1 row updated | **0 rows updated → throw** |
| End | **COMMIT** | **ROLLBACK**, nothing saved |

### 4. Concurrency test: many threads, one seat

`LastSeatConcurrencyIntegrationTest` runs on real MySQL (Testcontainers):

1. Leave exactly **1** Economy seat on flight 1.
2. Start **20** threads, one per customer. Each waits at a starting line (`CountDownLatch`).
3. Release them all at once, so their checkouts overlap.
4. Count the outcomes.

```java
assertEquals(1, booked);                // exactly one customer gets the seat
assertEquals(19, soldOut);              // everyone else is refused
assertEquals(0, economySeatsLeft());    // never below zero
assertEquals(1, count("booking"));      // losers' bookings rolled back
assertEquals(1, count("passenger"));
assertEquals(1, count("payment"));
```

Any other error (a deadlock, a timeout) fails the test too.

**Proof that the test can catch the bug:** with `AND Available_Seats >= ?` temporarily removed, all 20 customers got the "last" seat and the test failed (`expected: <1> but was: <20>`). With the guard put back, it passes.

### 5. Other test changes

- `updateFlightSeats_doesNotGuardAgainstOverselling` became `updateFlightSeats_refusesToOversell`: asking for 5 seats when 2 are left now returns `false` and the count stays at 2.
- New `updateFlightSeats_canTakeTheLastSeats`: taking exactly the last 2 seats still works and leaves 0.
- New unit test `checkout_shouldThrow_whenSeatsAreNoLongerAvailable`: when the update changes no row, checkout throws "Not enough seats left in this class" and stops.

All 204 tests pass.
 bug