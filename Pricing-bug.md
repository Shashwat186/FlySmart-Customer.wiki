## Why the change was required

The price a customer paid was decided by the **browser**, not the server.

The booking form calculated the total in JavaScript and put it in a hidden field:

```html
<input type="hidden" id="hiddenPrice" name="price" value="0">
```

```javascript
const totalPrice = (seatPrice + durationMinutes * 10) * (numAdults + numChildren);
hiddenPriceInput.value = totalPrice.toFixed(2);
```

The server then trusted that number completely:

```java
// BookingController.showPaymentPage
@RequestParam("price") String totalPriceStr
...
totalPrice = Double.parseDouble(totalPriceStr);
session.setAttribute("totalPrice", totalPrice);

// PaymentController.processPayment → saved as the booking price and the payment amount
(Double) session.getAttribute("totalPrice")
```

Anything in the browser can be changed by the user: with browser dev tools, Postman, or by editing the request. So anyone could change `price` to `1` and book 3 seats worth ₹15,000 for ₹1. The server would save ₹1 as the booking price and the payment amount.

That is what was happening. The test `knownBug_priceIsTakenFromTheBrowserNotTheDatabase` sent `price=1` and the database stored **₹1**.

```mermaid
sequenceDiagram
    participant B as Browser
    participant BC as BookingController
    participant S as HTTP session
    participant PC as PaymentController
    participant DB as Database

    B->>B: JavaScript calculates price
    Note over B: user edits hidden field to 1
    B->>BC: POST /booking/payment price=1
    BC->>S: totalPrice = 1
    B->>PC: POST /booking/processPayment
    PC->>S: read totalPrice
    PC->>DB: booking.total_price = 1, payment.Amount = 1
```

The rule this breaks: **never trust money values that come from the client.** The client may show a price, but only the server may decide it.

There was a second problem: the form and the rest of the app disagreed on the price.

| Where | Formula | 3 Economy seats on SW-101 |
|---|---|---|
| Search results | `flight_seats.price` per seat | ₹5,000 per seat |
| Booking form (what was charged) | `(seat_class.price + flight minutes × 10) × seats` | ₹18,900 |

`flight_seats.price` is the price set for **this** flight. `seat_class.price` is a generic price for the class across all flights, and the duration charge existed only in the JavaScript.

---

## How the change was made

The goal: the server works out the price from the database, at checkout, and ignores any price the browser sends.

**Price = `flight_seats.price` × number of seats.**

### 1. Repository: read the seat price

`BookingSearchRepository` got a method that reads this flight's price for the chosen class:

```java
public Optional<Double> findSeatPrice(int flightId, int seatClassId) {
    return jdbcClient.sql("SELECT price FROM flight_seats WHERE Flight_ID = ? AND Seat_Class_ID = ?")
            .params(flightId, seatClassId)
            .query(Double.class)
            .optional();
}
```

It returns `Optional.empty()` if the flight doesn't sell that class.

### 2. Service: calculate the price inside checkout

`BookingCheckoutService.checkout()` now works out the price first, before writing anything, and uses it for the booking and the payment:

```java
@Transactional
public CheckoutResult checkout(CheckoutRequest request) {
    // 0. Price, worked out here from the database. Never taken from the browser.
    double totalPrice = totalPrice(request.flightId(), request.seatClassId(), request.numberOfSeats());

    int bookingId = repository.createBooking(..., totalPrice, ...);   // booking price
    ...
    repository.createPayment(bookingId, ..., totalPrice);            // payment amount
    ...
    return new CheckoutResult(bookingId, totalPrice, passengers, flightDetails);
}

private double totalPrice(int flightId, int seatClassId, int numberOfSeats) {
    if (numberOfSeats < 1) {
        throw new BookingException("A booking needs at least one seat");
    }
    double seatPrice = repository.findSeatPrice(flightId, seatClassId)
            .orElseThrow(() -> new BookingException(
                    "Seat class " + seatClassId + " is not sold on flight " + flightId));
    return seatPrice * numberOfSeats;
}
```

Because this runs inside the `@Transactional` checkout from the previous change, the price is read and charged in the same all-or-nothing unit. If the seat class doesn't exist on that flight, or no seats are requested, checkout throws before writing anything.

### 3. Remove the price from everything the browser controls

| Place | Before | After |
|---|---|---|
| `BookingController.showPaymentPage` | Read `@RequestParam("price")`, saved it in the session | No price parameter; nothing price-related in the session |
| `CheckoutRequest` record | Had a `totalPrice` field | Field removed; there is no way to pass a price in |
| `PaymentController` | Read `totalPrice` from the session | Gets the charged price from `CheckoutResult.totalPrice()` for the confirmation page |
| `form.jsp` | Hidden `price` input sent to the server | Hidden input removed |

Removing `totalPrice` from `CheckoutRequest` is the important part: the service can't use a client price by mistake, because there is no field to carry one.

```mermaid
sequenceDiagram
    participant B as Browser
    participant PC as PaymentController
    participant S as BookingCheckoutService
    participant DB as Database

    B->>PC: POST /booking/processPayment (no price)
    PC->>S: checkout(request without a price)
    S->>DB: SELECT price FROM flight_seats
    DB-->>S: 5000
    S->>S: 5000 x 3 seats = 15000
    S->>DB: booking.total_price = 15000, payment.Amount = 15000
    S-->>PC: CheckoutResult(totalPrice = 15000)
    PC->>B: confirmation page shows 15000
```

### 4. The form shows the same price the server charges

The form still shows a total, but only for display. Two changes make it match what checkout charges:

- `SeatClassRepositoryImpl.findByFlightIdWithAvailableSeats` now returns this flight's `flight_seats.price` for each class, instead of the generic `seat_class.price`. The dropdown uses that price.
- The JavaScript dropped the duration charge:

```javascript
// Display only: the server works out the real price at checkout with the same formula.
const totalPrice = seatPrice * (numAdults + numChildren);
totalPriceSpan.textContent = totalPrice.toFixed(2);
```

Customers now pay less than before: the duration charge (flight minutes × 10 per seat) is gone. For 3 Economy seats on SW-101 the total goes from ₹18,900 to ₹15,000.

### 5. Tests

- **Tampered price is ignored** (`BookingFlowIntegrationTest`, real MySQL): the test sets this flight's Economy price to ₹4,200 (the generic class price stays ₹5,000). It checks the form shows ₹4,200, then submits `price=1` from the browser. The booking, the payment and the confirmation page all show **₹12,600** (3 × 4,200). This replaced `knownBug_priceIsTakenFromTheBrowserNotTheDatabase`.
- **Correct price charged** (`BookingCheckoutServiceIntegrationTest`): checkout charges `flight_seats.price × seats`, not `seat_class.price`.
- **Bad requests write nothing:** a seat class the flight doesn't sell, or zero seats, throws before any row is written.
- **Repository** (`BookingSearchRepositoryIntegrationTest`): `findSeatPrice()` returns the right price for each class and is empty for a class the flight doesn't sell.
- **Controller** (`BookingControllerTest`): a `price` sent by the browser is not stored anywhere.

All 201 tests pass.
