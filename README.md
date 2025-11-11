# Sqills/Siemens - Inventory Only Ticketing Assignment

This repository contains my solution in Go for the "Inventory Only Ticketing" programming assignment. 
The primary focus of this implementation is on **architectural quality, correctness, and testability**, as emphasized in the assignment brief.

## How to Run

The application is designed as a library and does not run a standalone HTTP server. All functionality is validated through a comprehensive test suite.

### Running the Tests

To run all scenario and validation tests, use the standard Go test command from the root of the project:

```sh
go test -v ./...
```

### Running the Benchmarks

A benchmark for the reservation endpoint is included to evaluate performance under load. To run it:

```sh
go test -bench=. ./...
```

## Architectural and Design Decisions

The solution is built using a **Layered Architecture** to ensure a clean separation of concerns, making the system modular and easy to maintain.

1.  **`/api` (Transport Layer):** Simulates the "REST without HTTP" interface as specified. It is responsible for parsing requests, calling the service, and formatting responses.
2.  **`/domain` (Core/Business Layer):** This is the heart of the application. It contains the core business logic (`ReservationService`), domain models (`Booking`, `Seat`), and the repository interfaces that define the contract for data persistence.
3.  **`/repository` (Data Access Layer):** Provides the concrete `InMemory` implementations of the repository interfaces. This allows the application to be fully self-contained.

### Key Architectural Choices

*   **Repository Pattern & Dependency Injection:** The service layer depends on repository interfaces (`InventoryRepository`, `BookingRepository`), not concrete types. This is the cornerstone of the design, making the application highly testable and allowing the in-memory storage to be swapped for a real database (e.g., PostgreSQL) with **zero changes to the business logic**.

*   **Atomic Reservations:** To prevent race conditions and ensure data integrity, the `MakeReservation` process is atomic. All requested seats in a booking (including multi-leg journeys) are first validated and then passed to a single `ReserveSeats` method. This method performs all checks and reservations within a single locked transaction, guaranteeing that a booking either succeeds completely or fails completely with no partial state.

*   **Interval-Based Occupancy:** Seat availability is tracked using integer intervals representing station indexes on a route. This is a robust and correct model that handles any number of non-overlapping reservations on a single seat for the same service.

## Assumptions Made

*   **Route Data:** The routes for Paris-London, Paris-Amsterdam, etc., have been created with at least two intermediate stops as required.
*   **"Between" Stations:** The conductor query "passengers between two stations" was interpreted as the segment connecting two *consecutive* stops. The code enforces this to avoid ambiguity.
*   **Calais Query Inconsistency:** The assignment asks for a passenger in "Calais" on service 5160 (Paris-Amsterdam). As Calais is not on this route, I made the documented assumption in the test case to query for "Lille" (a valid station) to prove the functionality works correctly.

## Trade-offs & Future Improvements

*   **In-Memory vs. Production:** The current in-memory solution uses a single mutex, which would be a bottleneck at scale. The clear next step is to implement the repository interfaces with a transactional database to handle high concurrency.

*   **Completeness vs. Quality:** In line with the prompt, I prioritized the correctness and atomicity of the reservation flow over implementing every possible conductor query. The implemented queries are sufficient to demonstrate the model's capabilities.

*   **Extensibility:** The architecture is designed for easy extension. Adding features like cancellations, pricing, or a real HTTP interface would primarily involve changes in the `api` and `service` layers, with minimal impact on the core domain.# study-sqills
