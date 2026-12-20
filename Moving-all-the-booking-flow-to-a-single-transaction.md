> **Modernisation item:** Real transactions
> **Branch:** `feature/transactional-booking` · **Date:** 2026-12-21
> **Area:** Booking checkout (`/booking/processPayment`)

Making checkout all-or-nothing: the booking, passengers, payment and seat update now commit together or not at all.

## Contents

- [TL;DR](#tldr)
- [Why this was needed](#why-this-was-needed)
- [Background: what a transaction is](#background-what-a-transaction-is)
- [Root cause: why the old rollback did nothing](#root-cause-why-the-old-rollback-did-nothing)
- [The fix: how it works](#the-fix-how-it-works)
- [Code changes](#code-changes)
- [How it is tested](#how-it-is-tested)
- [Common `@Transactional` mistakes](#common-transactional-mistakes)
- [What this change does not fix](#what-this-change-does-not-fix)
- [Interview notes](#interview-notes)
- [Glossary](#glossary)

---

## TL;DR

| | |
|---|---|
| **Problem** | A failed payment left a booking and its passengers in the database. The controller called `rollback()`, but every repository method had used its own auto-committed connection. |
| **Fix** | The checkout steps moved into one `@Transactional` service method, `BookingCheckoutService.checkout()`. The repository was rewritten on `JdbcClient`, so all its statements run on the transaction's connection. |
| **Proof** | Integration tests on real MySQL force a failure partway through and check that no rows remain. A control test removes the transaction and shows the bug comes back. |
| **Result** | Five database steps, one connection, one commit or one rollback. |

---

## Why this was needed

Booking a ticket is not one action. It is five database steps:

| # | Statement | Meaning |
|---|---|---|
| 1 | `INSERT booking` | "Asha booked flight SW-101" |
| 2 | `INSERT passenger` × 3 | "Asha, Ravi and Kiran are on it" |
| 3 | `INSERT payment` | "₹15,000 paid by UPI" |
| 4 | `UPDATE flight_seats` | "10 seats left → 7" |
| 5 | `SELECT` flight details | Data for the confirmation page |

These only make sense together. If the payment step fails after steps 1–2 are saved:

| What's left in the database | Consequence |
|---|---|
| A booking with no payment | A free ticket, or a booking the customer never paid for |
| Passengers attached to it | They show up in the customer's "My Bookings" |
| Seats not reduced | The seat can be sold again |
| Customer sees "Payment failed" | They retry and create a **second** booking |

This was happening. The existing test `knownBug_failedPaymentLeavesHalfABookingBehind` showed that a failed payment left **1 booking and 3 passengers** behind.

---

## Background: what a transaction is

A transaction is a group of statements the database treats as one unit: either **all** are saved (`COMMIT`) or **none** are (`ROLLBACK`). This is the **A in ACID, Atomicity**.

```sql
-- success
BEGIN;
  INSERT INTO booking ...;
  INSERT INTO passenger ...;
  INSERT INTO payment ...;
  UPDATE flight_seats ...;
COMMIT;      -- everything saved at once

-- failure
BEGIN;
  INSERT INTO booking ...;
  INSERT INTO passenger ...;
  INSERT INTO payment ...;   -- ERROR
ROLLBACK;    -- booking and passengers are erased too
```

> [!IMPORTANT]
> **A transaction belongs to one database connection.** `BEGIN`, every statement, and the `COMMIT`/`ROLLBACK` must all go through the **same** connection. A statement sent on a different connection is not part of the transaction.

---

## Root cause: why the old rollback did nothing

The old `PaymentController` looked correct:

```java
connection = dataSource.getConnection();      // connection A
connection.setAutoCommit(false);              // "BEGIN" on A
bookingRepository.createBooking(...);
bookingRepository.createPassenger(...);
bookingRepository.createPayment(...);         // fails
...
connection.rollback();                        // ROLLBACK on A
```

But every repository method did this:

```java
connection = dataSource.getConnection();      // a NEW connection every time
```

`dataSource` is a **connection pool** (HikariCP). Each `getConnection()` returns a different connection, and a new connection is in **auto-commit** mode, where every statement is saved the moment it runs.

```mermaid
sequenceDiagram
    participant C as PaymentController
    participant A as Connection A
    participant R as Repository
    participant P as Pool (new connection each call)

    C->>A: setAutoCommit(false)  (BEGIN)
    C->>R: createBooking()
    R->>P: getConnection() → B
    Note over P: INSERT booking → auto-COMMIT ✅ saved
    C->>R: createPassenger() ×3
    R->>P: getConnection() → C, D, E
    Note over P: INSERT passenger → auto-COMMIT ✅ saved
    C->>R: createPayment()
    R->>P: getConnection() → F
    Note over P: INSERT payment ❌ ERROR
    C->>A: rollback()
    Note over A: Nothing to undo:<br/>A never ran a statement
```

The rollback was real, but it ran on an empty transaction. All the actual writes had already been saved on other connections.

> [!NOTE]
> The fix is not "add a transaction". A transaction already existed. The fix is **make every statement run on the transaction's connection.**

---

## The fix: how it works

Two pieces work together. **Neither works alone.**

### Piece 1: `@Transactional` opens the transaction and binds its connection to the thread

At startup Spring sees `@Transactional` on `BookingCheckoutService.checkout()`. It does not give the controller the real object. It gives a **proxy**, a generated wrapper that adds work before and after the method:

```mermaid
flowchart TD
    A[Controller calls checkoutService.checkout] --> B[Spring proxy: TransactionInterceptor]
    B --> C[Take ONE connection from the pool]
    C --> D[setAutoCommit false = BEGIN]
    D --> E[Bind connection to current thread<br/>TransactionSynchronizationManager]
    E --> F[Run the real checkout: 5 steps]
    F -->|returns normally| G[COMMIT]
    F -->|throws RuntimeException| H[ROLLBACK]
    G --> I[Unbind and return connection to pool]
    H --> I
```

"Bind to the thread" means the connection is stored in a `ThreadLocal`, a slot that only the thread handling this HTTP request can reach.

### Piece 2: `JdbcClient` uses the bound connection

| Old repository | New repository |
|---|---|
| `dataSource.getConnection()` | `jdbcClient.sql(...)` |
| Always takes a **new** connection from the pool | Calls `DataSourceUtils.getConnection(dataSource)` |
| Never sees the transaction | Uses the thread's transaction connection if there is one; otherwise takes a new one |

`JdbcTemplate` behaves the same way; `JdbcClient` is its newer, fluent API (Spring 6.1+).

### Together

```mermaid
sequenceDiagram
    participant C as PaymentController
    participant S as Proxy (@Transactional)
    participant T as BookingCheckoutService
    participant R as Repository (JdbcClient)
    participant A as Connection A

    C->>S: checkout(request)
    S->>A: BEGIN, bind to thread
    S->>T: checkout(request)
    T->>R: createBooking()
    R->>A: INSERT booking (pending)
    T->>R: createPassenger() ×3
    R->>A: INSERT passenger (pending)
    T->>R: createPayment()
    R->>A: INSERT payment ❌
    R-->>T: DataAccessException
    T-->>S: exception
    S->>A: ROLLBACK (all pending rows erased)
    S-->>C: exception
    C->>C: show "paymentFailed"
```

| Combination | Result |
|---|---|
| `@Transactional` + old repositories | Transaction opens; repositories ignore it. **Still broken.** |
| `JdbcClient` without `@Transactional` | No bound connection; every statement auto-commits. **Still broken.** |
| `@Transactional` + `JdbcClient` | One connection, one transaction. **Works.** |

### Why the exception type matters

By default Spring rolls back **only on unchecked exceptions** (`RuntimeException`, `Error`). On a **checked** exception such as `SQLException`, it **commits**.

| | Old | New |
|---|---|---|
| Repository throws | `SQLException` (checked) | `DataAccessException` (unchecked) |
| With `@Transactional` | Would **commit** the half-done booking | **Rolls back** |

`JdbcClient` converts every database error into Spring's unchecked `DataAccessException`, so rollback happens without extra configuration. `BookingException` is unchecked too.

### Why a service and not the controller

1. **Separation of concerns.** The controller handles HTTP: session, form fields, which page to show. The service holds the business rule, "a booking is these five writes, all or nothing."
2. **Short transactions.** A transaction holds a connection and row locks while it is open. A service method covers only the database work, not page rendering.
3. **Testable on its own.** Tests call `checkout()` directly, with no web request.
4. **Clear outcome.** If `checkout()` returns, the booking is committed. If it throws, the booking was rolled back. The controller only chooses a page.

---

## Code changes

### Files

| File | Status | Purpose |
|---|---|---|
| `service/BookingCheckoutService.java` | new | The `@Transactional` checkout method |
| `booking/search/repository/BookingSearchRepository.java` | changed | Raw JDBC → `JdbcClient` |
| `controller/PaymentController.java` | changed | Connection, commit and rollback code removed; calls the service |
| `dto/CheckoutRequest.java` | new | Input record (session and form data) |
| `dto/CheckoutResult.java` | new | Output record (booking ID, passengers, flight details) |
| `service/BookingCheckoutServiceIntegrationTest.java` | new | Rollback tests on real MySQL |
| `service/BookingCheckoutServiceTest.java` | new | Unit tests for step order and card-type rules |
| `controller/PaymentControllerTest.java` | changed | Mocks the service instead of the database |
| `controller/BookingFlowIntegrationTest.java` | changed | The "known bug" test now expects nothing saved |
| `booking/.../BookingSearchRepositoryIntegrationTest.java` | changed | No more `throws SQLException`; test for `isRegisteredEmail()` |
| `test/resources/db/clean.sql` | changed | Comment only |

The 6 changed files lost 531 lines and gained 216; the 5 new files add 397 lines. Most of the removed lines were the hand-written open/close-connection code.

### 1. Repository: raw JDBC → `JdbcClient`

<details>
<summary><b>Before</b>: about 40 lines per method, a new connection each time</summary>

```java
public void createPassenger(int bookingId, String name, String email, Integer age,
        boolean isRegistered, int linkRegId) throws SQLException {
    Connection connection = null;
    PreparedStatement pstmt = null;
    try {
        connection = dataSource.getConnection();          // its OWN connection
        pstmt = connection.prepareStatement(
            "INSERT INTO passenger (Booking_ID, name, email, age, Is_Registered, Link_Reg_ID) "
          + "VALUES (?, ?, ?, ?, ?, ?)");
        pstmt.setInt(1, bookingId);
        pstmt.setString(2, name);
        if (email != null) pstmt.setString(3, email); else pstmt.setNull(3, Types.VARCHAR);
        if (age != null)   pstmt.setInt(4, age);      else pstmt.setNull(4, Types.INTEGER);
        pstmt.setBoolean(5, isRegistered);
        pstmt.setInt(6, linkRegId);
        pstmt.executeUpdate();                            // auto-commits here
    } finally {
        if (pstmt != null) try { pstmt.close(); } catch (SQLException e) {}
        if (connection != null) try { connection.close(); } catch (SQLException e) {}
    }
}
```
</details>

**After:**

```java
public void createPassenger(int bookingId, String name, String email, Integer age,
                            boolean isRegistered, int linkRegId) {
    jdbcClient.sql("INSERT INTO passenger (Booking_ID, name, email, age, Is_Registered, Link_Reg_ID) "
                 + "VALUES (?, ?, ?, ?, ?, ?)")
              .params(bookingId, name, email, age, isRegistered, linkRegId)
              .update();
}
```

- Joins the active transaction automatically
- Null values handled without `setNull`
- No `throws SQLException`; errors become unchecked `DataAccessException`
- No manual `close()`

Generated booking ID, via `KeyHolder`:

```java
KeyHolder keyHolder = new GeneratedKeyHolder();
jdbcClient.sql("INSERT INTO booking (...) VALUES (...)").params(...).update(keyHolder);
return keyHolder.getKey().intValue();
```

Other repository changes:
- **Added `isRegisteredEmail(email)`:** replaces the controller's own connection code for the "does this email have an account?" check.
- **Removed `verifyBookingExists()`:** it ran a `SELECT` and never looked at the result.

### 2. New service: `BookingCheckoutService`

```java
@Service
public class BookingCheckoutService {

    private final BookingSearchRepository repository;

    @Transactional
    public CheckoutResult checkout(CheckoutRequest request) {
        // 1. Booking row
        int bookingId = repository.createBooking(...);

        // 2. Passengers
        for (Adult adult : request.adults())
            repository.createPassenger(bookingId, adult.getName(), adult.getEmail(), null,
                    repository.isRegisteredEmail(adult.getEmail()), request.userId());
        for (Child child : request.children())
            repository.createPassenger(bookingId, child.getName(), null, child.getAge(), false, request.userId());

        // 3. Payment
        repository.createPayment(bookingId, ...);

        // 4. Seats
        repository.updateFlightSeats(request.flightId(), request.seatClassId(), request.numberOfSeats());

        // 5. Confirmation data; a missing flight also undoes steps 1-4
        FlightDetails details = repository.getFlightDetails(request.flightId());
        if (details == null) throw new BookingException("Flight " + request.flightId() + " not found");

        return new CheckoutResult(bookingId, passengers, details);
    }
}
```

> [!NOTE]
> **Behaviour change:** if the flight details can't be loaded at the end, the booking is now rolled back. Before, the code would have crashed *after* the booking was saved.

### 3. Controller: about 100 lines → a thin HTTP layer

<details>
<summary><b>Before</b>: the controller managed its own connection</summary>

```java
Connection connection = null;
try {
    connection = dataSource.getConnection();
    connection.setAutoCommit(false);
    bookingId = bookingRepository.createBooking(...);    // different connection
    bookingRepository.verifyBookingExists(bookingId);
    for (Adult adult : adults)
        bookingRepository.createPassenger(..., checkRegistrationStatus(adult.getEmail()), ...);
    ...
    connection.commit();
    // build view
} catch (SQLException e) {
    connection.rollback();                               // rolls back nothing
    return new ModelAndView("paymentFailed");
} finally {
    connection.close();
}
```
</details>

**After:**

```java
CheckoutRequest request = new CheckoutRequest(
        (Integer) session.getAttribute("flightId"), ...,
        new CheckoutRequest.PaymentDetails(paymentMode, cardNumber, ...));

CheckoutResult result;
try {
    result = checkoutService.checkout(request);   // committed if it returns
} catch (DataAccessException | BookingException e) {
    return new ModelAndView("paymentFailed");     // already rolled back; session kept for retry
}
BOOKING_SESSION_ATTRIBUTES.forEach(session::removeAttribute);
// build the confirmation view from result
```

### 4. Records for input and output

```java
public record CheckoutRequest(int flightId, int seatClassId, int userId,
        int numberOfAdults, int numberOfChildren,
        List<Adult> adults, List<Child> children,
        double totalPrice, PaymentDetails payment) { ... }

public record CheckoutResult(int bookingId, List<Passenger> passengers, FlightDetails flightDetails) { }
```

The service never touches `HttpSession`. It takes plain data and returns plain data, which keeps the layers apart and makes the service easy to test.

---

## How it is tested

All integration tests run against **real MySQL in Docker (Testcontainers)**, the same engine as production. An in-memory database would not prove MySQL's behaviour.

### `BookingCheckoutServiceIntegrationTest`

| Test | How the failure is caused | Expected |
|---|---|---|
| `checkout_commitsEveryRow_whenAllStepsSucceed` | None | 1 booking, 3 passengers, 1 payment, seats 10 → 7 |
| `checkout_rollsBackBookingAndPassengers_whenPaymentInsertFails` | Pays with `'Wallet'`; MySQL's `Payment_Mode` enum rejects it **after** the booking and passengers are written | 0 / 0 / 0, seats still 10 |
| `checkout_rollsBackEverything_whenFailureComesAfterTheLastWrite` | A repository subclass throws **after all four writes** | 0 / 0 / 0, seats still 10 |
| `control_withoutTheTransaction_theSameFailureLeavesHalfABookingBehind` | Same as the Wallet test, but **without** the Spring proxy | 1 booking, 3 passengers left behind (the old bug) |

#### Forcing a failure at a chosen step

```java
BookingSearchRepository failsAfterSeatUpdate = new BookingSearchRepository(jdbcClient) {
    @Override
    public FlightDetails getFlightDetails(int flightId) {
        throw new IllegalStateException("Simulated crash after every write");
    }
};
BookingCheckoutService service = withSpringTransactions(new BookingCheckoutService(failsAfterSeatUpdate));
```

A service created with `new` has no proxy, so it has no transaction. The helper wraps it in the same interceptor Spring uses for the real bean:

```java
private BookingCheckoutService withSpringTransactions(BookingCheckoutService target) {
    ProxyFactory factory = new ProxyFactory(target);
    factory.setProxyTargetClass(true);
    factory.addAdvice(new TransactionInterceptor(transactionManager, new AnnotationTransactionAttributeSource()));
    return (BookingCheckoutService) factory.getProxy();
}
```

> [!TIP]
> **Why not `@MockBean`?** Every integration test shares one Spring context and therefore one MySQL container. `@MockBean` changes the context's configuration, which starts a second context and a second container, slowing the whole run.

#### Why the control test matters

It removes the transaction and checks the bug comes back. That shows the rollback tests depend on the transaction, so they can't pass by accident.

### Other test changes

| Test | Change |
|---|---|
| `BookingFlowIntegrationTest` | `knownBug_failedPaymentLeavesHalfABookingBehind` → `failedPayment_rollsBackTheWholeBooking`; now expects 0 rows and the session kept for retry |
| `PaymentControllerTest` | Mocks `BookingCheckoutService`; checks the request built from the session, the view, session clean-up, and the failure page |
| `BookingCheckoutServiceTest` | Unit test: step order, registered-email lookup, card type kept only for card payments, missing flight throws |
| `BookingSearchRepositoryIntegrationTest` | Added `isRegisteredEmail_isTrueOnlyForAnExistingAccount` |

**Result:** `./mvnw verify` with **196 tests passing, 0 failures.**

---

## Common `@Transactional` mistakes

Most of these follow from one fact: **`@Transactional` works through a proxy.**

| # | Mistake | What happens | Fix |
|---|---|---|---|
| 1 | Calling the method from inside the same class (`this.checkout()`) | The call skips the proxy, so there is **no transaction** | Call it from another bean |
| 2 | `@Transactional` on a `private` method | The proxy can't wrap it, so the annotation is **silently ignored** | Use a public method |
| 3 | Throwing a checked exception | Spring **commits** | `@Transactional(rollbackFor = Exception.class)`, or use unchecked exceptions |
| 4 | Catching the exception inside the method and returning normally | Spring **commits** the half-done work | Let the exception leave the method |
| 5 | Calling `dataSource.getConnection()` directly | Ignores the transaction (**this project's original bug**) | Use `JdbcClient` / `JdbcTemplate`, or `DataSourceUtils.getConnection()` |
| 6 | Slow external calls inside the transaction (payment provider, email) | Holds the connection and locks for too long | Do them before the transaction, or after commit |

---

## What this change does not fix

| Issue | Status | Next step |
|---|---|---|
| **Overselling.** Two users booking the last seat at once can both succeed; seats can go negative | Pinned by `updateFlightSeats_doesNotGuardAgainstOverselling` | `UPDATE ... WHERE Available_Seats >= ?`; treat 0 rows updated as "sold out" and throw, and the transaction undoes the booking |
| Price comes from the browser | Pinned by `knownBug_priceIsTakenFromTheBrowserNotTheDatabase` | Calculate the price on the server from `flight_seats.price` |
| Full card number stored in plain text | Pinned by `knownBug_fullCardNumberIsStoredInPlainText` | Store only the last 4 digits or a token |
| No `paymentFailed` page exists | — | Add the JSP |

> [!NOTE]
> Transactions make each booking all-or-nothing. They do **not** stop two bookings from conflicting with each other. That is a separate problem: concurrency, or isolation (the **I** in ACID).

---

## Interview notes

### 30-second answer

> "Our booking flow wrote to four tables, and the controller called rollback on failure, but each repository took its own auto-commit connection from the pool. So the rollback ran on a connection that had done nothing, and a failed payment left orphan bookings. I moved the flow into a single `@Transactional` service method and moved the repositories to `JdbcClient`. Spring's transaction proxy binds one connection to the thread, and `JdbcClient` picks that connection up, so all the writes share one transaction. Because `JdbcClient` throws unchecked `DataAccessException`s, any failure rolls everything back. I proved it with an integration test on real MySQL that forces a failure partway and checks no rows remain, plus a control test without the proxy showing the bug comes back."

### Likely questions

<details>
<summary><b>How does <code>@Transactional</code> work internally?</b></summary>

Spring creates a proxy around the bean. On each call, `TransactionInterceptor` asks the `PlatformTransactionManager` (here `JdbcTransactionManager`) to start a transaction. That takes a connection, sets `autoCommit=false`, and binds it to the thread through `TransactionSynchronizationManager`. After the method finishes, the interceptor commits, or rolls back if a matching exception was thrown, then unbinds the connection and returns it to the pool.
</details>

<details>
<summary><b>How does the repository know about the transaction?</b></summary>

`JdbcTemplate` and `JdbcClient` get connections through `DataSourceUtils.getConnection()`, which returns the connection bound to the current thread if there is one. Code that calls `dataSource.getConnection()` directly bypasses this.
</details>

<details>
<summary><b>Which exceptions cause a rollback?</b></summary>

By default, `RuntimeException` and `Error`. Checked exceptions commit unless you configure `rollbackFor`. Spring's `DataAccessException` is a `RuntimeException`.
</details>

<details>
<summary><b>Why does calling a <code>@Transactional</code> method from the same class not work?</b></summary>

The call goes through `this`, the real object, not the proxy, so the interceptor never runs.
</details>

<details>
<summary><b>What is transaction propagation?</b></summary>

What happens when a transactional method calls another one. `REQUIRED`, the default, joins the existing transaction or starts one if there is none. `REQUIRES_NEW` suspends the outer transaction and starts an independent one, for example for an audit log that must be saved even if the booking fails. Others: `SUPPORTS`, `MANDATORY`, `NEVER`, `NOT_SUPPORTED`, `NESTED` (savepoints).
</details>

<details>
<summary><b>Does a transaction stop two users booking the last seat?</b></summary>

Not on its own. Under MySQL's default isolation (`REPEATABLE READ`), two transactions can both read "1 seat" and both subtract. Fixes: a conditional update (`WHERE Available_Seats >= ?`, then check rows affected), `SELECT ... FOR UPDATE` (pessimistic lock), or a version column (optimistic locking).
</details>

<details>
<summary><b>Why test on real MySQL instead of H2?</b></summary>

The rollback test depends on MySQL rejecting an invalid `ENUM` value, and on MySQL's transaction behaviour. H2 behaves differently in both. Testcontainers runs the same database engine as production.
</details>

<details>
<summary><b>How did you prove the test would catch a regression?</b></summary>

A control test runs the same failure without the transaction proxy and asserts the half-written booking *is* left behind. If the transaction stopped working, the main tests would fail the same way.
</details>

<details>
<summary><b><code>JdbcClient</code> vs <code>JdbcTemplate</code>?</b></summary>

Both are Spring's JDBC helpers and both join transactions. `JdbcClient` (Spring 6.1+) is a fluent API over the same machinery: `jdbcClient.sql(...).param(...).query(...)`. `JdbcTemplate` uses method overloads.
</details>

---

## Glossary

| Term | Meaning |
|---|---|
| **Transaction** | A group of statements saved together (commit) or not at all (rollback) |
| **ACID** | Atomicity, Consistency, Isolation, Durability: the guarantees a transaction gives |
| **Auto-commit** | JDBC default: each statement is committed as soon as it runs |
| **Connection pool** | A set of reusable database connections (HikariCP in Spring Boot) |
| **Proxy** | A generated wrapper Spring puts around a bean to add behaviour such as transactions |
| **`TransactionInterceptor`** | The proxy logic that begins, commits and rolls back |
| **`TransactionSynchronizationManager`** | Holds the current transaction's connection in a `ThreadLocal` |
| **`DataSourceUtils`** | Returns the transaction's connection if there is one, else a new one |
| **`DataAccessException`** | Spring's unchecked wrapper for database errors |
| **Testcontainers** | Starts real services (MySQL here) in Docker for tests |
