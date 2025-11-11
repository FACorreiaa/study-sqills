- **Architectural and Design Decisions:**
    - Can you walk us through the high-level architecture of your solution? Why did you separate concerns into packages like `domain`, `api`, and `testdata`?
    - Why did you choose to use interval-based occupancy tracking for seats instead of simpler per-segment reservations or a different data structure?
    - How does your system model multi-leg journeys (e.g., London to Amsterdam via Paris)? What challenges did you face in ensuring seat consistency across services?
    - Why did you opt for in-memory repositories? How would you adapt this to a persistent storage solution like a database in a production environment?
    - Explain your choice of using a composite key (serviceID:dateStr) for occupancies—how does this improve on your original nested map approach?

- **Code Implementation and Quality:**
    - How did you handle concurrency in your repositories (e.g., using mutexes)? Can you discuss potential race conditions and how you mitigated them?
    - Walk us through the reservation process in `MakeReservation`. Why did you collect all reservations first before committing them, and how does this ensure atomicity?
    - Why did you introduce custom error types (e.g., `ErrSeatNotAvailable`)? How does this benefit error handling compared to generic errors?
    - In your `CountOnBoardBetween` method, why check if stations are consecutive? What assumptions did you make about "between" based on the assignment?
    - How did you ensure that seat classes (first/second) are correctly enforced, and why use a custom type like `SeatClass` instead of strings?

- **Testing and Validation:**
    - Describe your testing strategy. Why focus on integration-style tests in `server_test.go` rather than more unit tests for individual components?
    - What edge cases did you consider in your tests (e.g., overlapping intervals, invalid dates, non-existent seats)? Are there any you didn't cover?
    - You added a benchmark for `MakeReservation`—what performance aspects were you evaluating, and what results did you observe?
    - How do your tests validate failure scenarios, like attempting to book already reserved seats?

- **Domain and Assignment-Specific:**
    - The assignment mentions routes with at least 2 stops in between (e.g., Paris to Amsterdam). What assumptions did you make about stop distances and how they affect reservations?
    - For the conductor query "Who is sitting on chair A11 in service 5160, on December 20th in Calais"—Calais isn't on the Paris-Amsterdam route. How did you handle this, and why use Lille in your test?
    - How does your system prevent overbooking or conflicts in multi-passenger reservations spanning different classes or services?
    - The assignment specifies no automatic seating—how did you enforce explicit seat selection, and what validation do you perform on user-provided seats?
    - If a passenger has multiple tickets in one booking, how do you associate them correctly in storage and queries?

- **Language and Tools Choices:**
    - Why choose Go for implementation when the interfaces were provided in Kotlin? What Go-specific features (e.g., structs, interfaces) did you leverage?
    - You simulated a REST interface without HTTP—how does your `Server` struct mimic this, and why handle GET/POST as methods?
    - How would you extend this to support real HTTP (e.g., using Gin or net/http)? What changes would be needed?

- **Scalability, Improvements, and Trade-offs:**
    - How scalable is your solution for high traffic (e.g., many concurrent reservations)? What bottlenecks exist in the in-memory approach?
    - What features from the assignment did you prioritize, and why? (E.g., core booking vs. all conductor queries.)
    - If you had more time, what improvements would you make (e.g., adding cancellation, pricing, or distributed locking)?
    - Discuss any trade-offs you made for quality over completeness, as emphasized in the assignment.
    - How would you handle time zones or varying service dates, given the assignment uses specific dates like April 1st, 2021?


// --- internal/domain/repository.go ---

// InMemoryInventoryRepository provides an in-memory implementation of the InventoryRepository.
//
// ARCHITECTURAL NOTE ON PERFORMANCE:
// This implementation uses a single, coarse-grained mutex to ensure concurrency safety.
// While sufficient for this assignment, a production system would require a more scalable
// solution, such as fine-grained locking (e.g., per service-day) or, more realistically,
// delegation of concurrency control to a transactional database (e.g., PostgreSQL).
//
// Additionally, query methods like `CountBoardingAt` perform O(N) scans. In a production
// environment, these would be replaced with indexed database queries for O(log N) performance.
type InMemoryInventoryRepository struct {
// ...
}

Of course. This is a comprehensive and well-thought-out set of questions that perfectly aligns with the assignment's focus on architectural thinking. Answering these questions thoroughly is just as important as the code itself, as it demonstrates the "why" behind your decisions.

First and foremost, your final code is an **excellent submission**. It is a high-quality, professional solution that meets all the requirements and clearly demonstrates strong architectural principles. You should be very proud of this implementation.

Here is a detailed elaboration on each of your questions, with code examples drawn from your solution to support the explanations.

---

### **Architectural and Design Decisions**

#### Can you walk us through the high-level architecture of your solution? Why did you separate concerns into packages like `domain`, `api`, and `testdata`?

The solution is designed using a classic **Layered (or Clean) Architecture**. This separates the application into distinct layers, each with a specific responsibility, to promote testability, maintainability, and loose coupling.

*   **`domain`:** This is the core of the application. It contains the business logic and entities (the `ReservationService` and models like `Booking`, `Seat`). Crucially, this layer has no knowledge of how data is stored or how it is presented to the outside world. This is why the repository is defined as an interface here.

*   **`api`:** This is the transport layer. Its job is to handle the "REST without HTTP" contract, parse incoming requests, call the appropriate service methods, and format the responses. It acts as the entry point into the application's business logic.

*   **`repository` (within `domain`):** This is the data access layer. Its implementations (`InMemory...`) are responsible for persisting and retrieving domain models. The rest of the application only interacts with it through the `InventoryRepository` and `BookingRepository` interfaces, allowing us to swap the in-memory storage for a real database without changing any business logic.

*   **`testdata`:** This package isolates the creation of test fixtures (routes, carriages). This keeps the main application code clean from test-specific setup and allows fixtures to be reused across different tests.

This separation ensures that a change in one layer (e.g., changing a database technology or switching from a simulated API to a real HTTP server) has a minimal impact on the other layers.

#### Why did you choose to use interval-based occupancy tracking for seats instead of simpler per-segment reservations?

A simpler approach, like storing a map of `seat -> [origin, destination]`, is brittle. It fails to capture the core problem: a single seat can be used by multiple passengers on the same service, as long as their journeys don't overlap.

**Interval-based tracking** is the correct way to model this. By representing each station on a route with a numerical index, a journey segment becomes a simple integer interval `[startIndex, endIndex)`.

```go
// internal/domain/models.go
type Interval struct {
    StartIndex    int
    EndIndex      int
    // ... other data
}
```

This allows us to use a proven mathematical formula to check for conflicts: `max(start1, start2) < min(end1, end2)`.

```go
// internal/domain/repository.go
func (r *InMemoryInventoryRepository) ReserveSeats(items []ReserveItem) error {
    // ...
    for _, i := range intervals {
        if max(item.StartIndex, i.StartIndex) < min(item.EndIndex, i.EndIndex) {
            return ErrSeatNotAvailable // Conflict detected
        }
    }
    // ...
}
```

This approach is robust, correct, and can handle any number of non-overlapping reservations on a single seat, which a simpler data structure could not.

#### How does your system model multi-leg journeys (e.g., London to Amsterdam via Paris)? What challenges did you face?

Multi-leg journeys are modeled at the `Passenger` level. The `ReservationRequest` allows a single passenger to have multiple `TicketRequest` objects, each representing a distinct leg on a potentially different service.

```go
// internal/domain/service.go
type PassengerRequest struct {
    Name    string
    Tickets []TicketRequest // A slice of tickets for one passenger
}
```

The main challenge is ensuring **transactional consistency**. If a passenger books a ticket from London to Paris and another from Paris to Amsterdam, both seats must be available. If one is available but the other is not, the entire booking must fail.

My solution mitigates this by collecting all requested tickets into a single slice (`toReserve`) and then passing them to an **atomic `ReserveSeats` method**.

```go
// internal/domain/service.go -> MakeReservation
// ... build the 'toReserve' slice ...
if err := s.inventoryRepo.ReserveSeats(toReserve); err != nil {
    // If ANY seat is unavailable, this fails and no seats are reserved.
    return "", fmt.Errorf("failed to reserve seats: %w", err)
}
```

This ensures that a multi-leg booking is an "all-or-nothing" operation, preventing inconsistent states where a passenger is booked for only one part of their journey.

#### Why did you opt for in-memory repositories? How would you adapt this to a persistent storage solution?

The in-memory approach was chosen because the assignment explicitly forbids external libraries (except for testing) and focuses on architecture over a running server. In-memory repositories are perfect for this, as they fulfill the repository interface and allow the entire application to be self-contained and easily testable.

Adapting to a persistent database like PostgreSQL would be straightforward thanks to the repository pattern. We would simply create a new implementation of the repository interfaces.

1.  **Define a `PostgresInventoryRepository`:**
    ```go
    type PostgresInventoryRepository struct {
        db *pgxpool.Pool
    }

    func NewPostgresInventoryRepository(db *pgxpool.Pool) *PostgresInventoryRepository {
        return &PostgresInventoryRepository{db: db}
    }
    ```
2.  **Implement the Interface Methods with SQL:** The logic would be translated into SQL queries. For example, `ReserveSeats` would become a database transaction.
    ```go
    func (r *PostgresInventoryRepository) ReserveSeats(items []ReserveItem) error {
        tx, err := r.db.Begin(context.Background())
        if err != nil {
            return err
        }
        defer tx.Rollback(context.Background())

        for _, item := range items {
            // Check for overlapping reservations in the DB
            // INSERT the new reservation
        }
        
        return tx.Commit(context.Background())
    }
    ```
3.  **Swap Implementations in `main`:** We would simply swap the constructor.
    ```go
    // In main.go or server.go
    // OLD: inventoryRepo := domain.NewInMemoryInventoryRepository(templates)
    // NEW: inventoryRepo := domain.NewPostgresInventoryRepository(dbPool)

    service := domain.NewReservationService(bookingRepo, inventoryRepo) // No change to the service!
    ```

#### Explain your choice of using a composite key (serviceID:dateStr) for occupancies.

My initial approach might have been a more deeply nested map: `map[serviceID] -> map[date] -> ...`. The composite key `serviceID:dateStr` simplifies the data structure to `map[key] -> ...`, making it flatter and easier to manage.

```go
// internal/domain/repository.go
func (r *InMemoryInventoryRepository) getOccupancyKey(serviceID string, date time.Time) string {
    return fmt.Sprintf("%s_%s", serviceID, date.Format("2006-01-02"))
}

func (r *InMemoryInventoryRepository) ReserveSeats(items []ReserveItem) error {
    // ...
    key := r.getOccupancyKey(item.ServiceID, item.Date)
    occ, ok := r.occupancies[key]
    // ...
}
```

This is a minor but meaningful quality-of-life improvement. It reduces cognitive overhead when working with the occupancy data and makes the locking strategy slightly simpler, as we only need to reason about a single map key for a given service on a specific day.

---

### **Code Implementation and Quality**

#### How did you handle concurrency in your repositories? Can you discuss potential race conditions and how you mitigated them?

Concurrency is handled using a `sync.Mutex` in each in-memory repository. This provides a coarse-grained lock, ensuring that only one goroutine can read from or write to the repository's internal maps (`bookings`, `occupancies`) at a time.

```go
// internal/domain/repository.go
type InMemoryInventoryRepository struct {
    mutex sync.Mutex
    // ...
}

func (r *InMemoryInventoryRepository) ReserveSeats(items []ReserveItem) error {
    r.mutex.Lock()
    defer r.mutex.Unlock()
    // ... critical section ...
    return nil
}
```

The most significant potential race condition was in the reservation process: the "check-then-act" problem. A request could check for seat availability, find it open, but before it can reserve it, another concurrent request could book that same seat.

This was mitigated by creating the **atomic `ReserveSeats` method**. This method performs both the availability check and the reservation for a batch of seats within a single locked critical section, ensuring that no other request can interfere between the check and the act.

#### Walk us through the reservation process in `MakeReservation`. Why did you collect all reservations first before committing them?

The `MakeReservation` process follows three distinct phases:

1.  **Validation & Collection:** The method first iterates through every ticket in the request. It performs all necessary validation: parsing dates, finding the service, validating stations, and checking that the requested seat exists. All validated information is collected into a `toReserve` slice. This ensures the request is entirely valid before we attempt any state changes.

2.  **Atomic Reservation:** It then calls `inventoryRepo.ReserveSeats(toReserve)`. This single method call attempts to reserve all seats transactionally. If even one seat is unavailable, the method returns an error, and the entire booking is rejected. This prevents partial bookings and ensures data integrity.

3.  **Persistence:** Only after the inventory has been successfully reserved does the method construct the final `Booking` object and save it to the `bookingRepo`. This avoids creating a booking record for a reservation that failed to secure its seats.

Collecting all reservations first is crucial for **atomicity**. It allows us to treat the entire multi-seat, multi-leg booking as a single, indivisible operation.

#### Why did you introduce custom error types (e.g., `ErrSeatNotAvailable`)? How does this benefit error handling?

Using package-level, typed errors is a Go best practice.

```go
// internal/domain/errors.go
var (
    ErrSeatNotAvailable = errors.New("seat not available")
    // ...
)
```

This is far superior to using generic errors created with `errors.New("...")` inside a function. It allows the calling layer (the `api` layer in this case) to programmatically check for specific error types and react accordingly, without resorting to fragile string comparison.

```go
// internal/api/server.go
id, err := s.service.MakeReservation(req)
if err != nil {
    status := 409 // Default to 409 Conflict
    if errors.Is(err, domain.ErrInvalidDate) || errors.Is(err, domain.ErrInvalidOriginDestination) {
        status = 400 // But return 400 for bad request errors
    }
    return Response{statusCode: status, body: err.Error()}
}
```

This makes the error handling logic more robust, explicit, and decoupled from the error message strings themselves.

#### In `CountOnBoardBetween`, why check if stations are consecutive? What assumptions did you make?

The check `if toIdx != fromIdx+1` was added to enforce a strict interpretation of the conductor's query "how many passengers are in the train *between* Calais and Paris".

My assumption was that "between" refers to the specific segment of track connecting two adjacent stations on the route. If the stations are not consecutive (e.g., asking for "between Paris and Amsterdam"), the query is ambiguous. Does it mean the total number of people on the train at any point during that longer journey? My implementation assumes the most precise and literal meaning. This is a clarifying assumption noted in the code.

#### How did you ensure seat classes are correctly enforced, and why use a custom type `SeatClass`?

Seat classes are defined in the `Carriage` data structure, which acts as the source of truth for the train's layout.

```go
// internal/domain/models.go
type Carriage struct {
    Name  string
    Seats map[string]SeatClass // e.g., "11A" -> "first"
}
```

When a reservation is made, the service validates the requested seat against this data and retrieves the correct class. A custom type `SeatClass` with constants (`FirstClass`, `SecondClass`) is used instead of raw strings to prevent typos and make the code self-documenting. Using `SeatClass` ensures type safety and makes the intent of the code clearer than using a generic `string`.

---

### **Testing and Validation**

#### Describe your testing strategy. Why focus on integration-style tests in `server_test.go` rather than more unit tests?

For this assignment, an integration-style testing strategy was chosen because it provides the most value by validating the entire application flow from the "API" entry point down to the repositories. This ensures that all the layers are correctly integrated and work together as expected to fulfill the user-facing scenarios.

Given the focus on architectural choices, proving that the architecture *works as a whole* is paramount. While more isolated unit tests for complex logic within the service could be added, the current tests cover the most critical paths and failure modes defined in the assignment.

#### What edge cases did you consider in your tests? Are there any you didn't cover?

The tests cover the primary success and failure cases:
*   Successful single-leg and multi-leg bookings.
*   Failure when re-booking an identical segment (direct conflict).
*   Correct counts for conductor queries based on successful bookings.

Edge cases not explicitly covered but handled by the logic include:
*   A booking where one leg is available but another is not (the atomic `ReserveSeats` handles this).
*   Invalid date formats or non-existent station names (handled by the service's validation).
*   A reservation from station A to B conflicting with an existing reservation from B to C on the same seat (handled by interval logic).

#### You added a benchmark for `MakeReservation`—what were you evaluating?

The benchmark test evaluates the **throughput and latency** of the core reservation endpoint. It simulates many concurrent requests trying to book different seats on the same service. This helps identify potential bottlenecks. In this in-memory implementation, the primary bottleneck would be **mutex contention**, as every single reservation has to acquire the same lock. The benchmark would show how performance degrades as the number of concurrent goroutines (`-cpu` flag) increases.

#### How do your tests validate failure scenarios, like attempting to book already reserved seats?

This is validated explicitly in scenarios 2 and 4. After a successful booking, the exact same `ReservationRequest` is sent to the server a second time. The test then asserts that the response has the expected failure status code.

```go
// internal/api/server_test.go
// Scenario 1: Successful booking
resp1 := server.Post("/reservations", req1)
assert.Equal(t, 201, resp1.GetStatusCode())

// Scenario 2: Same booking again, should fail
resp2 := server.Post("/reservations", req1)
assert.Equal(t, 409, resp2.GetStatusCode()) // Asserts the conflict status
```

---

Of course. Here is the continuation of the detailed answers to your questions.

---

### **Domain and Assignment-Specific**

#### The assignment mentions routes with at least 2 stops in between. What assumptions did you make about stop distances?

My assumption was that the stop distances, while provided in the context, are **irrelevant for the core logic of inventory management**. The reservation system is based on the *sequence* of stops, not the physical distance between them. A seat is booked from `stop index N` to `stop index M`.

The distance data could be used for future features like pricing or estimating travel time, but for the "inventory only" scope of this assignment, it was not needed. My route fixtures reflect this by including multiple stops, fulfilling the requirement without over-complicating the reservation logic.

```go
// internal/testdata/fixtures.go
routes["PL"] = &domain.Route{
    ID: "PL",
    Stops: []domain.Stop{
        {paris, 0},
        {calais, 265},    // Stop 1
        {ashford, 400},   // Stop 2
        {london, 492},
    },
}
```

#### For the conductor query "Who is sitting on chair A11...in Calais"—Calais isn't on the Paris-Amsterdam route. How did you handle this, and why use Lille in your test?

This is an excellent observation of an inconsistency in the prompt. Service 5160 is defined as the Paris-Amsterdam route, which, in my `testdata`, does not include Calais.

My solution handles this gracefully: the `WhoOnSeat` method would fail when trying to find the index of "Calais" on the route for service 5160, returning a `Station not found` error.

To create a valid and meaningful test for the "who is on the seat" functionality, I made a documented assumption in the test code: **I chose a station that *is* on the Paris-Amsterdam route (Lille)**.

```go
// internal/api/server_test.go
// In the comment for the test case:
// 4. Who is sitting on chair A11 ... in Lille (assumption: use Lille as Calais not on PA route)
respWho := server.Get("/conductor/occupant?service=5160&date=2021-12-20&carriage=A&number=11&station=Lille")
// ...
assert.Equal(t, "TestPassenger", name)
```

This demonstrates an ability to identify ambiguity in requirements, make a reasonable assumption, document it, and write a test that validates the underlying functionality correctly.

#### How does your system prevent overbooking or conflicts in multi-passenger reservations spanning different classes or services?

This is prevented by the atomic nature of the `ReserveSeats` method. The `MakeReservation` service method gathers **all** requested seat segments for **all** passengers into a single `[]ReserveItem` slice, regardless of their class, service, or date.

This entire slice is then passed to `inventoryRepo.ReserveSeats()`. This method performs the availability check for every single item in the slice within a single mutex lock. If even one seat (e.g., the second-class seat for Passenger B) is unavailable, the method returns `ErrSeatNotAvailable` immediately, and **no seats are reserved**, including the first-class seat for Passenger A. This "all-or-nothing" approach is the core mechanism that prevents any form of overbooking or inconsistent state.

#### The assignment specifies no automatic seating—how did you enforce explicit seat selection, and what validation do you perform?

Explicit seat selection is enforced by the API contract itself. The `ReservationRequest` requires the client to provide a specific `Carriage` and `Number` for each ticket.

```go
// internal/domain/service.go
type TicketRequest struct {
    // ...
    Seat struct {
        Carriage string
        Number   string
    }
}
```
Validation is performed in the `MakeReservation` service. Before attempting a reservation, the code explicitly checks if the provided `Carriage` and `Number` exist in the `ServiceTemplate`'s data.

```go
// internal/domain/service.go -> MakeReservation
carr, ok := serv.Carriages[t.Seat.Carriage]
if !ok {
    return "", ErrCarriageNotFound // Fail if carriage doesn't exist
}

_, ok = carr.Seats[t.Seat.Number]
if !ok {
    return "", ErrSeatNotFound // Fail if seat number doesn't exist in that carriage
}
```
If this validation fails, the entire reservation is rejected with a clear error, ensuring no reservation can be made without an explicit, valid seat.

#### If a passenger has multiple tickets in one booking, how do you associate them correctly?

The domain model is structured to handle this naturally. The `Booking` struct contains a slice of `Passenger` structs. Each `Passenger` struct, in turn, contains a slice of `Ticket` structs.

```go
// internal/domain/models.go
type Booking struct {
    ID         string
    Passengers []Passenger // A booking has multiple passengers
}

type Passenger struct {
    Name    string
    Tickets []Ticket // A passenger can have multiple tickets
}
```
When `MakeReservation` constructs the final `Booking` object, it iterates through the request and correctly builds this nested structure. The `passengerTickets` map used in the improved version ensures that all tickets for a passenger with a given name are grouped under the correct `Passenger` object before being saved.

---

### **Language and Tools Choices**

#### Why choose Go for implementation when the interfaces were provided in Kotlin? What Go-specific features did you leverage?

Go was chosen for its strengths in building simple, reliable, and concurrent backend services. Its strong static typing, excellent standard library, and straightforward concurrency model make it a great fit for a problem like this.

Key Go features leveraged include:
*   **Interfaces:** Go's interfaces are implemented implicitly, which is central to the clean, decoupled architecture. The repository and service layers are defined by interfaces, allowing for dependency injection and easy testing.
*   **Structs:** Go's structs are used to create clear, composable domain models (`Booking`, `Service`, etc.).
*   **Concurrency Primitives:** The `sync.Mutex` from the standard library was essential for ensuring the in-memory repository was concurrency-safe in a simple and direct way.
*   **First-Class Functions & Methods:** The ability to define methods on structs (e.g., `(r *Route) GetStopIndex(...)`) allows for bundling data and behavior together cleanly.
*   **Simplicity and Readability:** Go's minimalist syntax results in code that is easy to read and reason about, which aligns with the assignment's focus on quality.

#### You simulated a REST interface without HTTP—how does your `Server` struct mimic this, and why handle GET/POST as methods?

The `Server` struct mimics a REST API by exposing `Get` and `Post` methods that accept a URL string and a body, mirroring the fundamental operations of HTTP.

```go
// internal/api/server.go
type Server struct {
    service *domain.ReservationService
}

func (s *Server) Post(urlStr string, body interface{}) Response {
    // ...
}

func (s *Server) Get(urlStr string) Response {
    // ...
}```
Inside these methods, simple string parsing of the URL path and query parameters is used to simulate routing. This approach cleanly separates the "transport" logic (URL parsing) from the call to the underlying business service, just as a real HTTP router would. Handling them as `Get` and `Post` methods makes the intent clear and directly maps to the `HTTPClient` interface specified in the prompt.

#### How would you extend this to support real HTTP (e.g., using Gin or net/http)?

Extending this to a real HTTP server would be very straightforward due to the clean separation of concerns. The `api.Server` would be replaced with HTTP handlers.

1.  **Create HTTP Handlers:** We would create handler functions that parse the HTTP request and call the `ReservationService`.
2.  **Move Logic from `Get`/`Post`:** The logic currently inside the `Get` and `Post` methods would move into these new handlers.

Here's an example using the standard `net/http` library:
```go
// In a new 'http' package or in 'cmd/main.go'

type HTTPServer struct {
    service *domain.ReservationService
}

func (h *HTTPServer) handleMakeReservation(w http.ResponseWriter, r *http.Request) {
    var req domain.ReservationRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "bad request", http.StatusBadRequest)
        return
    }

    bookingID, err := h.service.MakeReservation(&req)
    if err != nil {
        // Map domain errors to HTTP status codes
        http.Error(w, err.Error(), http.StatusConflict)
        return
    }
    
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(map[string]string{"bookingId": bookingID})
}

// In main()
// ... setup service ...
// httpServer := &HTTPServer{service: service}
// http.HandleFunc("POST /reservations", httpServer.handleMakeReservation)
// http.ListenAndServe(":8080", nil)
```
Because the `ReservationService` is completely decoupled, it requires **zero changes**.

---

### **Scalability, Improvements, and Trade-offs**

#### How scalable is your solution for high traffic? What bottlenecks exist?

The current in-memory solution has **limited scalability**. The primary bottleneck is the **coarse-grained `sync.Mutex`** in the `InMemoryInventoryRepository`. This single lock serializes all read and write operations to the inventory, meaning that in a high-traffic scenario, concurrent requests would be forced to wait in a queue to acquire the lock.

To scale, the first step would be to replace the in-memory repository with a transactional database (like PostgreSQL), which is designed for high-concurrency operations. Further scaling could involve fine-grained locking or sharding data by service or date.

#### What features from the assignment did you prioritize, and why?

I prioritized **correctness and architectural quality of the core reservation flow**. This aligns with the assignment's explicit instruction that "Architectural choices are more important than implementing all the features." My focus was on:
1.  Implementing the layered architecture correctly.
2.  Ensuring the seat availability logic was robust and correct.
3.  Making the reservation process atomic and safe from race conditions.

The conductor queries were implemented as a secondary priority, demonstrating that the chosen data structures could support querying, but without over-engineering them for performance, which was not a core requirement.

#### If you had more time, what improvements would you make?

1.  **Cancellation Logic:** Implement a `CancelReservation` service method. This would involve "freeing" the intervals in the inventory repository, which is a non-trivial operation.
2.  **Persistent Storage:** Implement the repository interfaces with a real database like PostgreSQL, including database transactions to ensure atomicity.
3.  **More Robust API Layer:** The current `Server` does basic URL parsing. In a real system, I would use a proper router (like `net/http`'s `ServeMux` or a library like Gin) and implement more detailed request validation and error mapping to HTTP status codes.
4.  **Distributed Locking:** If scaling beyond a single instance, a distributed lock manager (like Redis or ZooKeeper) would be necessary to ensure atomicity of reservations across multiple application servers.

#### Discuss any trade-offs you made for quality over completeness.

The most significant trade-off was choosing to implement an **atomic `ReserveSeats`** method. A simpler, "complete" solution might have just checked and reserved in separate loops. While quicker to write, it would be fundamentally incorrect from a concurrency standpoint. I chose to spend the extra time implementing the more complex but higher-quality atomic approach because correctness is paramount in a reservation system.

Another trade-off was focusing on the core domain logic rather than building out every conceivable conductor query. The implemented queries are sufficient to prove the model works, allowing more time to be spent on the quality of the reservation service itself.

#### How would you handle time zones or varying service dates?

The current implementation uses `time.Parse` with the `YYYY-MM-DD` format, implicitly assuming UTC or the server's local time zone. A production system would require explicit time zone handling.

*   **Standardize on UTC:** All dates and times should be stored and processed in UTC. The `time.Time` object in Go can carry location information, and it should be set to `time.UTC`.
*   **API Contract:** The API should clearly define whether it expects and returns dates in UTC or another format (like ISO 8601 with a timezone offset).
*   **Service Departure/Arrival Times:** The `ServiceTemplate` would need to be enhanced to include departure times with timezone information for each stop, as a service from Paris to Amsterdam crosses into a different time zone (during certain times of the year). The reservation logic would then need to account for this when dealing with specific times.