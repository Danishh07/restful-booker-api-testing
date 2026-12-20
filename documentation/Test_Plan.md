# Test Plan — RESTful Booker API Testing Suite

## 1. Objective
Verify the functional behavior, authentication flow, full booking CRUD lifecycle, JSON schema contracts, data-driven booking creation, and error handling of the **Restful Booker** public practice API (`https://restful-booker.herokuapp.com`) using **Postman**, **Newman CLI**, **Ajv**, and **GitHub Actions CI**.

This project is designed as a clean, interview-ready QA Automation portfolio suite demonstrating REST API fundamentals, request chaining via environment variables, data-driven isolation from seeded records, and honest defect reporting.

---

## 2. Scope

### In Scope
- **Health & Availability:** `GET /ping`
- **Authentication:** `POST /auth` with valid and invalid credentials
- **Booking CRUD Lifecycle (Dynamic Chaining):**
  - `POST /booking` (Create booking and capture dynamic `bookingId`)
  - `GET /booking/{id}` (Read and verify created, updated, and deleted states)
  - `PUT /booking/{id}` (Full resource replacement with `Cookie: token={{token}}`)
  - `PATCH /booking/{id}` (Partial update verifying modified and preserved fields)
  - `DELETE /booking/{id}` (Cleanup deletion and subsequent `404` verification)
- **Negative & Error Handling Tests:**
  - Non-existent booking retrieval and deletion (`GET` / `DELETE /booking/99999999`)
  - Invalid and missing authentication tokens (`PUT` / `DELETE` on isolated temporary booking)
  - Missing required fields and invalid field data types (`POST /booking`)

- **JSON Schema Validation (Ajv):** Schema validation assertions inside `B2`, `B3`, and `DD2` verifying response structure, required keys, data types, and `YYYY-MM-DD` date formats
- **Data-Driven Testing (`test-data/bookings.json`):** Separate collection (`postman/Restful_Booker_DataDriven_Collection.json`) executing `DD1`–`DD3` across 3 guest booking payloads with automatic cleanup
- **Newman CLI & HTML Reporting (`newman-reporter-htmlextra`):** Automated CLI execution via `npm run test:suite` and `npm run test:data-driven`, generating HTML reports in `reports/suite-report.html` and `reports/data-driven-report.html`
- **GitHub Actions CI:** Automated workflow (`.github/workflows/api-tests.yml`) running both Newman suites on `push`/`pull_request` to `main` and `workflow_dispatch`, uploading HTML report artifacts

### Out of Scope
- Modifying or deleting any pre-loaded (seeded) bookings on the public API
- Performance, load, or stress testing
- Docker containers or custom backend server hosting
- UI integration (Playwright/Selenium) or database testing

---

## 3. Test Environment & Tools

| Component | Details |
|---|---|
| **API Under Test** | Restful Booker (Public Practice Playground API) |
| **Base URL** | `https://restful-booker.herokuapp.com` |
| **API Documentation** | https://restful-booker.herokuapp.com/apidoc/index.html |
| **Testing Tools** | Postman Desktop Application (Collection Runner) & Newman CLI (`newman`) |
| **HTML Reporter** | `newman-reporter-htmlextra` (`reports/suite-report.html`, `reports/data-driven-report.html`) |
| **Schema & Assertions** | JavaScript (`pm.test`, `pm.expect`) and `Ajv` JSON Schema validation |
| **CI/CD** | GitHub Actions (`.github/workflows/api-tests.yml`) |
| **Main Collection File** | `postman/Restful_Booker_Collection.json` (20 requests across 3 folders, 84 assertions) |
| **Data-Driven Collection** | `postman/Restful_Booker_DataDriven_Collection.json` + `test-data/bookings.json` (3 requests × 3 iterations, 39 assertions) |
| **Environment File** | `postman/Restful_Booker_Environment.json` |

### Environment Variables
| Variable | Initial Value | Purpose |
|---|---|---|
| `baseUrl` | `https://restful-booker.herokuapp.com` | Target API base URL |
| `username` | `admin` | Public demo username documented by Restful Booker |
| `password` | `password123` | Public demo password documented by Restful Booker |
| `token` | `""` (empty) | Populated dynamically by `B1` (`POST /auth`) for the CRUD lifecycle and cleanup |
| `bookingId` | `""` (empty) | Populated dynamically by `B2` (`POST /booking`), cleared in `B9` |
| `tempBookingId` | `""` (empty) | Populated dynamically by `C2` (`POST /booking`), cleared in `C5` |

---

## 4. Execution Strategy
1. **Sequential Execution:** Run the entire collection from top to bottom in Postman's **Collection Runner** (`Health & Authentication` -> `Booking CRUD Lifecycle` -> `Negative Testing`) so dependent variables (`token`, `bookingId`, `tempBookingId`) are populated and cleaned up in order.
2. **Test Data Isolation:** The suite creates its own bookings (`B2` and `C2`) and deletes them (`B8` and `C5`) so pre-loaded sample records are never altered.
3. **Required Headers:** Requests explicitly send `Content-Type: application/json` (for JSON payloads) and `Accept: application/json` (where JSON responses are expected) to avoid client-dependent defaults.
4. **Non-Brittle Timing Checks:** Response times are logged to the Postman Console (`pm.response.responseTime`) and asserted against a generous `5000 ms` threshold to accommodate free-tier Heroku cold starts or network latency.

---

## 5. Entry & Exit Criteria

### Entry Criteria
- `GET /ping` confirms the live API is reachable (`201 Created`).
- Both `Restful_Booker_Collection.json` and `Restful_Booker_Environment.json` are imported in Postman and `RESTful Booker Environment` is selected as active.

### Exit Criteria (Met — Executed 2026-12-17)
- All 20 requests executed sequentially in Postman Desktop Collection Runner (`A1` → `C8`).
- All 18 positive and auth-negative requests (`A1–A3`, `B1–B9`, `C1–C6`) passed (78 / 78 assertions).
- Known API validation defects (`C7` and `C8` returning HTTP `500` instead of `400`) were reproduced (response-time assertions passed; status assertions failed `400` vs `500`) and documented honestly in `documentation/Execution_Report.md` and `documentation/API_Test_Cases.md`.
- All temporary bookings (`bookingId`, `tempBookingId`) were cleaned up with no pre-loaded bookings modified.

---

## 6. Known API Limitations, Quirks & Defects

> [!WARNING]
> Restful Booker is a public practice playground API, **not** a production backend. It resets to 10 default bookings every **10 minutes** and intentionally includes non-standard behaviors and validation bugs for QA practice.

### Documented Quirks Observed During Live Verification (Step 0)
1. **Non-standard status codes:**
   - `GET /ping` and `DELETE /booking/{id}` return `201 Created` (`"Created"`) rather than `200 OK` / `204 No Content`.
   - `POST /auth` with invalid credentials returns `200 OK` with `{"reason": "Bad credentials"}` instead of `401 Unauthorized`.
   - `PUT` / `PATCH` / `DELETE` with missing or invalid `Cookie` token return `403 Forbidden` instead of `401 Unauthorized`.
   - `DELETE /booking/99999999` (non-existent ID with valid token) returns `405 Method Not Allowed` instead of `404 Not Found`.
2. **Header sensitivity:** Sending `POST /booking` with no `Accept` header returns `418 I'm a teapot`. Explicit `Accept: application/json` is required for reliable JSON responses.
3. **Known Input Validation Defects (C7 & C8):**
   - **`C7` (Missing required fields):** Sending `POST /booking` without `lastname` and `bookingdates` returns **`500 Internal Server Error`** instead of `400 Bad Request`.
   - **`C8` (Invalid input type):** Sending `POST /booking` with numeric `firstname: 123` returns **`500 Internal Server Error`** instead of `400 Bad Request`.
   - These are classified as **Known API Defects** rather than valid error-handling behavior. In Postman, `C7` and `C8` assert the expected `400 Bad Request` status code and are therefore expected to **fail** when the API returns `500 Internal Server Error`, surfacing these defects clearly during execution.
