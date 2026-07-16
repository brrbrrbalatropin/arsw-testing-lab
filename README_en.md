# ARSW - Comprehensive Testing Strategy

**Spring Boot · JUnit · Mockito · MockMvc · Playwright**

Lab assignment for the **Software Architecture (ARSW)** course — Escuela Colombiana de Ingeniería Julio Garavito, 2026-I.

---

## What is this project about?

This repository implements a **REST API for order management**, and on top of it, a **layered testing strategy**: from unit tests that validate business logic in isolation, through API tests that verify the HTTP contract, integration tests that confirm components work well together, all the way to end-to-end tests that automate the full flow from a real user's perspective, driving an actual browser.

The core idea: **a feature isn't "done" when it compiles — it's done when there's repeatable evidence that it behaves as expected, at every layer of the system.**

```
Unit tests
   ↓
API tests
   ↓
Integration tests
   ↓
Frontend end-to-end tests
```

---

## Tech stack

| Component | Technology |
|---|---|
| Backend | Spring Boot 4.1.0, Java 21 |
| Persistence | Spring Data JPA + H2 (in-memory) |
| Unit testing | JUnit 5, Mockito |
| API testing | MockMvc |
| Integration testing | Spring Boot Test |
| Frontend | Plain HTML + JavaScript |
| E2E testing | Playwright (Chromium, Firefox, WebKit) |
| Build | Maven |

---

## Project structure

```
arsw-testing-lab/
├── src/main/java/edu/eci/arsw/testing
│   ├── TestingApplication.java
│   ├── controller/OrderController.java
│   ├── service/OrderService.java
│   ├── repository/OrderRepository.java
│   ├── model/Order.java
│   ├── dto/CreateOrderRequest.java
│   ├── dto/OrderResponse.java
│   └── config/CorsConfig.java
├── src/test/java/edu/eci/arsw/testing
│   ├── service/OrderServiceTest.java
│   ├── controller/OrderControllerTest.java
│   └── integration/OrderIntegrationTest.java
├── frontend/
│   └── index.html
├── frontend-tests/
│   └── tests/orders.spec.js
├── images/
│   └── img.png
└── README.en.md
```

---

## The API

A minimal REST order service with two endpoints:

| Method | Route | Description |
|---|---|---|
| `POST` | `/orders` | Creates a new order |
| `GET` | `/orders/{id}` | Retrieves an order by ID |

Business rules:

- `customerId` cannot be blank.
- `total` must be at least 1.
- Orders with a total above $5,000,000 are automatically rejected.
- Every created order starts with `CREATED` status.

---

## Testing layers

### 1. Unit tests — `OrderServiceTest`

Validate `OrderService`'s business logic in complete isolation, mocking `OrderRepository` with Mockito. These are the fastest tests in the project since no Spring context is loaded.

- Successful order creation.
- Rejection when the total exceeds the allowed limit.
- Retrieval of an existing order by ID.
- Exception handling when the order doesn't exist.

### 2. API tests — `OrderControllerTest`

Validate the web layer using `@WebMvcTest` and `MockMvc`: HTTP status codes, JSON response structure, and input validation, without a real database.

- `POST /orders` with valid data → `201 Created`.
- `POST /orders` with invalid data → `400 Bad Request`.
- `GET /orders/{id}` → `200 OK` with the correct order.

### 3. Integration tests — `OrderIntegrationTest`

Load the full Spring Boot context with `@SpringBootTest` and verify that the service, repository, and H2 database work together end to end.

- Create an order and retrieve it by its generated ID, verifying the persisted data matches.

### 4. Frontend end-to-end tests — Playwright

A minimal frontend (`frontend/index.html`) was built to consume the API via `fetch`, and critical user flows were automated on top of it, running on **Chromium, Firefox, and WebKit** simultaneously.

- Successfully create an order and verify the displayed status is `CREATED`.
- Show an error message when the entered total is invalid.
- Create an order, dynamically capture its generated ID from the UI, and query it to verify the returned data matches.

**Latest test run — 9/9 tests passing across all 3 browsers:**

![Playwright test results](images/img.png)

---

## Running the project

**Backend** — run `TestingApplication.java` from IntelliJ. Available at `http://localhost:8080`.

**Backend tests** — right-click `src/test/java` → **Run 'All Tests'**.

**Frontend**

```cmd
cd frontend
npx http-server -p 5173
```

Available at `http://localhost:5173`.

**E2E tests** (with backend and frontend running)

```cmd
cd frontend-tests
npx playwright test
npx playwright show-report
```

---

## Author

**Daniel Rayo** — Software Architecture (ARSW), 2026-I
Escuela Colombiana de Ingeniería Julio Garavito