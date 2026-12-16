# Execution Report — RESTful Booker API Testing Suite

## 1. Execution Summary

| Field | Value |
|---|---|
| **Overall Execution Status** | **Executed** (Completed with 2 reproduced API validation defects) |
| **Target API** | `https://restful-booker.herokuapp.com` (Public Practice API) |
| **Collection** | `postman/Restful_Booker_Collection.json` (20 requests) |
| **Environment** | `postman/Restful_Booker_Environment.json` |
| **Execution Method** | Postman Desktop Application — Collection Runner (Sequential: `A1` → `C8`) |
| **Executed By** | Repository Owner (manual Postman Desktop run) |
| **Execution Date** | 2026-12-17 |
| **Total Requests Executed** | **20 / 20** (18 Passed, 2 Failed due to reproduced API defects) |
| **Total Assertions Executed** | **82** (**80 Passed**, **2 Failed**) |
| **Cleanup Status** | Both `bookingId` (`B8`/`B9`) and `tempBookingId` (`C5`) cleaned up successfully; no pre-loaded bookings altered |

### Summary by Folder

| Folder | Requests Executed | Requests Passed | Requests Failed | Total Assertions | Passed Assertions | Failed Assertions |
|---|---|---|---|---|---|---|
| **Health & Authentication** (`A1`–`A3`) | 3 | 3 | 0 | 13 | 13 | 0 |
| **Booking CRUD Lifecycle** (`B1`–`B9`) | 9 | 9 | 0 | 41 | 41 | 0 |
| **Negative Testing** (`C1`–`C8`) | 8 | 6 | 2 | 28 | 26 | 2 |
| **Total** | **20** | **18** | **2** | **82** | **80** | **2** |

---

## 2. Detailed Request Results

| ID | Folder | Request Name | Expected Status | Actual Status | Assertions (Passed / Total) | Response Time Check | Request Result | Notes |
|---|---|---|---|---|---|---|---|---|
| **TC-A1** | Health & Authentication | `A1 - Health Check (GET /ping)` | 201 | 201 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Confirmed API health (`"Created"`) |
| **TC-A2** | Health & Authentication | `A2 - Auth Valid Credentials (POST /auth)` | 200 | 200 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Verified non-empty `token` without saving |
| **TC-A3** | Health & Authentication | `A3 - Auth Invalid Credentials (POST /auth)` | 200 | 200 | 5 / 5 | `< 5000 ms` (Passed) | **Passed** | Verified `"Bad credentials"` without clearing `token` |
| **TC-B1** | Booking CRUD Lifecycle | `B1 - Generate Auth Token (POST /auth)` | 200 | 200 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Generated & saved `{{token}}` |
| **TC-B2** | Booking CRUD Lifecycle | `B2 - Create Booking (POST /booking)` | 200 | 200 | 6 / 6 | `< 5000 ms` (Passed) | **Passed** | Created booking & saved `{{bookingId}}` |
| **TC-B3** | Booking CRUD Lifecycle | `B3 - Get Created Booking (GET /booking/{{bookingId}})` | 200 | 200 | 5 / 5 | `< 5000 ms` (Passed) | **Passed** | Verified created fields & data types |
| **TC-B4** | Booking CRUD Lifecycle | `B4 - Full Update Booking (PUT /booking/{{bookingId}})` | 200 | 200 | 5 / 5 | `< 5000 ms` (Passed) | **Passed** | Full replacement with `Cookie: token={{token}}` |
| **TC-B5** | Booking CRUD Lifecycle | `B5 - Verify Booking After PUT (GET /booking/{{bookingId}})` | 200 | 200 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Confirmed PUT changes persisted |
| **TC-B6** | Booking CRUD Lifecycle | `B6 - Partial Update Booking (PATCH /booking/{{bookingId}})` | 200 | 200 | 5 / 5 | `< 5000 ms` (Passed) | **Passed** | Updated `firstname` & `totalprice`; preserved others |
| **TC-B7** | Booking CRUD Lifecycle | `B7 - Verify Booking After PATCH (GET /booking/{{bookingId}})` | 200 | 200 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Confirmed PATCH changes & preserved fields |
| **TC-B8** | Booking CRUD Lifecycle | `B8 - Delete Created Booking (DELETE /booking/{{bookingId}})` | 201 | 201 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Deleted created test booking |
| **TC-B9** | Booking CRUD Lifecycle | `B9 - Verify Deleted Booking Not Found (GET /booking/{{bookingId}})` | 404 | 404 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Confirmed `Not Found`; cleared `{{bookingId}}` |
| **TC-C1** | Negative Testing | `C1 - Get Non-Existent Booking (GET /booking/99999999)` | 404 | 404 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Confirmed `404 Not Found` |
| **TC-C2** | Negative Testing | `C2 - Setup Temp Booking for Auth Tests (POST /booking)` | 200 | 200 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Created temp booking & saved `{{tempBookingId}}` |
| **TC-C3** | Negative Testing | `C3 - Update Booking with Invalid Token (PUT /booking/{{tempBookingId}})` | 403 | 403 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Rejected invalid token with `403 Forbidden` |
| **TC-C4** | Negative Testing | `C4 - Delete Booking Without Auth Token (DELETE /booking/{{tempBookingId}})` | 403 | 403 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Rejected missing auth with `403 Forbidden` |
| **TC-C5** | Negative Testing | `C5 - Cleanup Temp Booking (DELETE /booking/{{tempBookingId}})` | 201 | 201 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Deleted temp booking & cleared `{{tempBookingId}}` |
| **TC-C6** | Negative Testing | `C6 - Delete Non-Existent Booking (DELETE /booking/99999999)` | 405 | 405 | 4 / 4 | `< 5000 ms` (Passed) | **Passed** | Verified documented `405 Method Not Allowed` |
| **TC-C7** | Negative Testing | `C7 - Create Booking with Missing Required Fields (POST /booking)` | 400 | **500** | **1 / 2** | `< 5000 ms` (Passed) | **Failed (API Defect)** | Status assertion failed (`400` vs `500`); response-time assertion passed |
| **TC-C8** | Negative Testing | `C8 - Create Booking with Invalid Input Types (POST /booking)` | 400 | **500** | **1 / 2** | `< 5000 ms` (Passed) | **Failed (API Defect)** | Status assertion failed (`400` vs `500`); response-time assertion passed |

---

## 3. Reproduced API Validation Defects & Documented Quirks

### Reproduced Defects (`C7` and `C8`)
Both negative validation failures reproduced cleanly during Postman Collection Runner execution with **no unexpected failures** anywhere else in the suite:

1. **DEF-01 (`TC-C7`) — Missing Required Fields Causes `500 Internal Server Error`:**
   - **Endpoint:** `POST /booking` (payload missing `lastname` and `bookingdates`)
   - **Expected Behavior:** `400 Bad Request` with a validation error response.
   - **Actual Observed Result:** Returned `500 Internal Server Error`.
   - **Assertion Breakdown:**
     - `Status code is 400 Bad Request (detects 500 API defect when failing)` → **Failed** (expected `400`, actual `500`).
     - `Response time is below 5000 ms` → **Passed**.
   - **Classification:** Reproduced Known API Defect (unhandled server error due to missing schema validation).

2. **DEF-02 (`TC-C8`) — Invalid Field Data Type (`firstname: 123`) Causes `500 Internal Server Error`:**
   - **Endpoint:** `POST /booking` (`firstname` sent as integer `123` instead of a string)
   - **Expected Behavior:** `400 Bad Request` rejecting invalid `firstname` type.
   - **Actual Observed Result:** Returned `500 Internal Server Error`.
   - **Assertion Breakdown:**
     - `Status code is 400 Bad Request (detects 500 API defect when failing)` → **Failed** (expected `400`, actual `500`).
     - `Response time is below 5000 ms` → **Passed**.
   - **Classification:** Reproduced Known API Defect (missing input type validation).

### Documented Non-Standard API Behaviors (Verified Passing)
- `GET /ping` (`A1`) and `DELETE /booking/{id}` (`B8`, `C5`) return `201 Created` (`"Created"`) instead of `200` / `204`.
- `POST /auth` with invalid credentials (`A3`) returns `200 OK` with `{"reason": "Bad credentials"}` instead of `401 Unauthorized`.
- `PUT` / `DELETE` with invalid or missing `Cookie` token (`C3`, `C4`) return `403 Forbidden` instead of `401 Unauthorized`.
- `DELETE /booking/99999999` (`C6`) returns `405 Method Not Allowed` instead of `404 Not Found`.
