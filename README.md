# RESTful Booker – API Testing Suite

A beginner-to-intermediate REST API testing portfolio project built with **Postman** and **JavaScript** Post-response assertions, targeting the public **Restful Booker** playground API.

> [!IMPORTANT]
> **Practice API Disclaimer:** This suite tests [Restful Booker](https://restful-booker.herokuapp.com/), a free public **practice API** created by Mark Winteringham for learning API testing. It is **not** a real production booking backend, intentionally includes API quirks/bugs for exploration, and **resets its sample data every 10 minutes**.

---

## Project Objective
Demonstrate practical QA Automation fundamentals in REST API testing:
- Structuring a clean, maintainable Postman collection across logical test folders
- Automating token authentication (`POST /auth`) and dynamic ID chaining (`bookingId`, `tempBookingId`) using Postman environment variables
- Validating full **CRUD** behavior (`POST`, `GET`, `PUT`, `PATCH`, `DELETE`) without modifying pre-loaded sample bookings
- Writing readable JavaScript Post-response assertions (`pm.test`, `pm.expect`) for status codes, headers, data types, and field persistence
- Designing negative test cases and documenting real API defects honestly

---

## Target API & Documentation
- **Base URL:** `https://restful-booker.herokuapp.com`
- **Official API Docs:** https://restful-booker.herokuapp.com/apidoc/index.html

---

## Tech Stack
- **API Client & Runner:** Postman Desktop Application (Collection Runner)
- **Test Assertions:** JavaScript (Postman Post-response scripts)
- **Data Format:** JSON
- **Documentation:** Markdown (`Test_Plan.md`, `API_Test_Cases.md`, `Execution_Report.md`)

---

## Features Covered

20 Postman requests covering authentication, CRUD, negative testing, verification, setup and cleanup.

1. **Folder A — Health & Authentication (3 requests)**
   - Health check (`GET /ping`) verifying `201 Created`
   - Token generation with valid credentials (`POST /auth`)
   - Error handling with invalid credentials (`POST /auth` -> `{"reason": "Bad credentials"}`)
2. **Folder B — Booking CRUD Lifecycle (9 requests)**
   - Generate auth token (`POST /auth`) -> saves `{{token}}`
   - Create booking (`POST /booking`) -> saves dynamic `{{bookingId}}`
   - Retrieve created booking (`GET /booking/{{bookingId}}`) and verify fields/types
   - Full update (`PUT /booking/{{bookingId}}`) with `Cookie: token={{token}}` + `GET` verification
   - Partial update (`PATCH /booking/{{bookingId}}`) verifying modified vs. preserved fields + `GET` verification
   - Delete created booking (`DELETE /booking/{{bookingId}}`) -> `201 Created`
   - Confirm deletion (`GET /booking/{{bookingId}}`) -> `404 Not Found` and clears `{{bookingId}}`
3. **Folder C — Negative Testing (8 requests)**
   - Retrieve non-existent booking ID (`GET /booking/99999999` -> `404 Not Found`)
   - Isolated temporary booking setup (`C2`) and cleanup (`C5`) so pre-loaded records are never touched
   - Invalid auth token on `PUT` (`C3` -> `403 Forbidden`)
   - Missing auth header on `DELETE` (`C4` -> `403 Forbidden`)
   - Delete non-existent booking ID (`C6` -> observed `405 Method Not Allowed`)
   - Missing required fields (`C7`) and invalid input data types (`C8`) -> documents known `500 Internal Server Error` API defects

---

## Project Structure

```text
restful-booker-api-testing/
├── postman/
│   ├── Restful_Booker_Collection.json
│   └── Restful_Booker_Environment.json
├── documentation/
│   ├── Test_Plan.md
│   ├── API_Test_Cases.md
│   └── Execution_Report.md
├── .gitignore
└── README.md
```

---

## How to Import into Postman

1. Download or clone this project folder to your computer.
2. Open the **Postman** desktop application.
3. Click **Import** (top-left of your workspace, or press `Ctrl + O` on Windows / `Cmd + O` on macOS).
4. Select or drag and drop both files from your local `restful-booker-api-testing` folder:
   - `postman/Restful_Booker_Collection.json`
   - `postman/Restful_Booker_Environment.json`
5. Confirm both the collection (**RESTful Booker - API Testing Suite**) and the environment (**RESTful Booker Environment**) are imported.
6. In the **top-right environment dropdown** in Postman, select **RESTful Booker Environment** (do not leave it on *No Environment*).

---

## How to Execute Using Collection Runner

> [!IMPORTANT]
> Always run the collection **sequentially from top to bottom**. Later requests depend on `token`, `bookingId`, and `tempBookingId` populated dynamically by earlier requests.

1. In Postman's left sidebar, click **Collections** and select **RESTful Booker - API Testing Suite**.
2. Click the **Run** button (or the three-dot menu `...` -> **Run collection**).
3. In the **Runner** tab:
   - Ensure all 3 folders (`Health & Authentication`, `Booking CRUD Lifecycle`, `Negative Testing`) are checked in top-to-bottom order (`A1` -> `C8`).
   - Confirm **RESTful Booker Environment** is selected in the top-right environment selector.
   - Leave **Iterations** set to `1` and **Delay** at `0 ms` (or `200 ms` if you want to watch each request step by step).
   - Check **Persist responses for a session** if you want to inspect response bodies afterward.
4. Click **Run RESTful Booker - API Testing Suite**.

---

## How to View Test Results

- **Summary View:** After the run finishes, Postman shows each request (`A1` through `C8`) along with green **PASS** or red **FAIL** badges for every JavaScript assertion in `Scripts > Post-response`.
- **Console Logs:** Open **View > Show Postman Console** (`Ctrl + Alt + C`) to see logged response times (in ms) for every request alongside raw request/response headers and bodies.
- **Document Your Run:** Results from the Postman Collection Runner execution are recorded in [Execution_Report.md](documentation/Execution_Report.md) and [API_Test_Cases.md](documentation/API_Test_Cases.md).

---

## Actual Execution Summary (Postman Desktop Collection Runner)

- **Execution Status:** Executed sequentially (`A1` → `C8`) in Postman Desktop Collection Runner (`2026-12-17`)
- **Requests:** **20 / 20 executed** — **18 passed** (`A1–A3`, `B1–B9`, `C1–C6`), **2 failed** (`C7`, `C8`)
- **Assertions:** **80 / 82 passed**, **2 failed** (response-time assertions passed on all 20 requests; both HTTP status assertions in `C7` and `C8` failed as expected when detecting `500` defects)
- **Cleanup:** Both the main CRUD booking (`B8`/`B9`) and temporary negative-test booking (`C5`) were deleted cleanly with no pre-loaded bookings altered
- **Reproduced API Validation Defects:**
  - `C7` (missing `lastname` and `bookingdates` on `POST /booking`): expected `400 Bad Request`, actual `500 Internal Server Error`
  - `C8` (numeric `firstname: 123` on `POST /booking`): expected `400 Bad Request`, actual `500 Internal Server Error`

---

## Known Limitations & Defects of the Public Practice API

- **10-Minute Auto-Reset:** Restful Booker resets to its 10 default records every 10 minutes. Avoid running the collection right as a reset occurs; if a mid-run reset clears `bookingId` or `token`, simply re-run from the top.
- **Non-Standard HTTP Status Codes:**
  - `GET /ping` and `DELETE /booking/{id}` return `201 Created` (`"Created"`) instead of `200` / `204`.
  - `POST /auth` with invalid credentials returns `200 OK` with `{"reason": "Bad credentials"}` instead of `401`.
  - Unauthorized `PUT`/`PATCH`/`DELETE` requests return `403 Forbidden` instead of `401`.
  - `DELETE` on a non-existent ID returns `405 Method Not Allowed` instead of `404`.
  - Sending `POST /booking` without an `Accept` header returns `418 I'm a teapot` (this collection explicitly sets `Accept: application/json`).
- **Known Validation Defects (`C7` & `C8`):**
  - Sending `POST /booking` with missing required fields (`C7`) or numeric `firstname: 123` (`C8`) returns **`500 Internal Server Error`** instead of `400 Bad Request`. The Postman tests for `C7` and `C8` assert `400 Bad Request`, so they are expected to **fail** when the API returns `500`—detecting and surfacing these known API defects.
