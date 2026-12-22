# Library Books API – API Documentation

| Field | Details |
| --- | --- |
| **API Name** | Library Books API |
| **Version** | v1.1.0 |
| **Status** | In Review |
| **Target Repo** | ArunVijay-VS/lib_management_mcp_api |
| **Target Branch** | AXW-C001-U001-api |
| **Owner Team** | – |
| **Technical Contact** | @ArunVijay-VS |
| **Last Updated** | 2026-12-22 |

## Overview

This API lets the librarian add, update, list, search and review book records. It refuses incomplete, invalid or duplicate books and names everything that needs correcting. The librarian's book screens ([ui-design.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/ui/ui-design.md)) are its only consumer.

No existing code in ArunVijay-VS/lib_management_mcp_api (empty repo)

---

## 1. API Type

| Attribute | Value |
| --- | --- |
| **API Style** | REST |
| **Communication** | Synchronous |
| **Protocol** | HTTP, on the local computer only (BR-06) |
| **Data Format** | application/json |
| **Exposure** | Internal: reachable only from the computer it runs on (BR-06) |
| **Authentication** | None: there is no sign-in yet (DEC-06) |
| **Rate Limit** | None |
| **Idempotent** | No. There is no idempotency key. Sending the same new book again is refused as a duplicate (BR-02), and sending the same update again leaves the same result |

---

## 2. Endpoint

### Base URLs

| Environment | Base URL |
| --- | --- |
| Local | `http://127.0.0.1:8000/library/v1` |
| Development, QA, UAT, Production | N/A – because the system runs only locally until sign-in is added (BR-06) |

### Endpoint Summary

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/books` | New. List books in title order, search them and narrow them by category (FR-03, FR-04) |
| `POST` | `/books` | New. Add a book (FR-01, FR-06) |
| `GET` | `/books/{bookId}` | New. Get one book to review (FR-05) |
| `PUT` | `/books/{bookId}` | New. Update a book's details (FR-02, FR-06) |

There is no delete operation (BR-05, OUT-01).

---

## 3. Request Body / Expected Parameters

### Endpoint: `GET /books`

#### Headers

| Header | Required | Example | Description |
| --- | --- | --- | --- |
| `Authorization` | No | – | Not used: no sign-in (DEC-06). The caller is the librarian |
| `X-Correlation-ID` | No | `3f2b6c1e-9a4d-4e2b-8c71-1d2e3f4a5b6c` | Traces the request in the log; the API creates one when it is left out |

#### Path Parameters

N/A – because the operation has none.

#### Query Parameters

| Name | Type | Required | Default | Description | Example |
| --- | --- | --- | --- | --- | --- |
| `searchText` | string | No | – (every book) | Found in any part of the title, author or ISBN, ignoring case. For the ISBN, spaces and hyphens are ignored too. Empty or only spaces means every book (Q-02, Q-06, AC-08) | `physics` |
| `category` | string (enum, BR-04) | No | – (every category) | Only books in this category (AC-08) | `History` |
| `pageNumber` | integer, 1 or more | No | `1` | Page to return, 20 books a page. A page after the last returns no books (Q-04, AC-06) | `3` |

**Search rules**
- A book is returned when `searchText` matches its title, author or ISBN, and it is in `category` when one is given.
- Spaces around `searchText` are removed first. Every character is matched literally: `%` and `_` are not wildcards.
- When `searchText` holds only spaces and hyphens, the ISBN is not searched, because nothing would be left to match.
- An ISBN is searched in the form it was recorded. The other form (10 or 13 characters) is not searched.
- Order is by title, ignoring case, then by when the book was added (DD-06).

#### Request Body Schema

N/A – because the operation has no body.

#### Example Request

```
GET /library/v1/books?searchText=physics&category=History&pageNumber=1 HTTP/1.1
Host: 127.0.0.1:8000
```

#### cURL Example

```bash
curl "http://127.0.0.1:8000/library/v1/books?searchText=physics&category=History&pageNumber=1"
```

### Endpoint: `POST /books`

#### Headers

| Header | Required | Example | Description |
| --- | --- | --- | --- |
| `Authorization` | No | – | Not used: no sign-in (DEC-06). The caller is the librarian |
| `Content-Type` | Yes | `application/json` | Request format; any other is refused with LIB-4000 |
| `X-Correlation-ID` | No | `3f2b6c1e-9a4d-4e2b-8c71-1d2e3f4a5b6c` | Traces the request in the log; the API creates one when it is left out |

#### Path Parameters

N/A – because the operation has none.

#### Query Parameters

N/A – because the operation has none.

#### Request Body Schema

Schema `BookRequest`, used by `POST /books` and `PUT /books/{bookId}`.

| Field | Type | Required | Constraints | Description |
| --- | --- | --- | --- | --- |
| `title` | string | Yes | 1–200 characters after spaces around it are removed (BR-01, Q-07) | Title of the book |
| `author` | string | Yes | 1–200 characters after spaces around it are removed (BR-01, Q-07) | Author of the book |
| `isbn` | string | Yes | Ignoring spaces and hyphens: 10 or 13 characters with a correct check digit; a 10-character ISBN may end in X or x (BR-07). No other book has it, in either form (BR-02, Q-05) | ISBN of the book |
| `category` | string (enum) | Yes | Fiction, Non-Fiction, Science, Technology, History, Biography, Children, Reference or Other (BR-04) | Category of the book |
| `numberOfCopies` | integer | Yes | 0–9999, whole number (BR-03, Q-07) | Total copies the library has |

**Checking rules**
- Every field is checked and every problem is returned together, at most one for each field (AC-03, Q-08).
- A field that is left out, null, empty or only spaces is reported as required (BR-01).
- `numberOfCopies` is checked in this order: required, whole number, not negative, at most 9,999. Text that isn't a number is reported as not a whole number.
- When the ISBN is valid, the duplicate check runs even if other fields have problems, so the librarian learns everything at once.
- **Duplicate check:** spaces and hyphens are removed, and a 10-character ISBN is changed to its 13-digit form (978, then its first nine digits, then a new check digit). Two books are duplicates when these 13 digits are the same.
- A field that isn't in this table is refused with LIB-4000.

#### Example Request

```
POST /library/v1/books HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
```

```json
{
  "title": "Physics Basics",
  "author": "Author 1",
  "isbn": "978-0-306-40615-7",
  "category": "Science",
  "numberOfCopies": 5
}
```

#### cURL Example

```bash
curl -X POST "http://127.0.0.1:8000/library/v1/books" \
  -H "Content-Type: application/json" \
  -d '{ "title": "Physics Basics", "author": "Author 1", "isbn": "978-0-306-40615-7", "category": "Science", "numberOfCopies": 5 }'
```

### Endpoint: `GET /books/{bookId}`

#### Headers

| Header | Required | Example | Description |
| --- | --- | --- | --- |
| `Authorization` | No | – | Not used: no sign-in (DEC-06). The caller is the librarian |
| `X-Correlation-ID` | No | `3f2b6c1e-9a4d-4e2b-8c71-1d2e3f4a5b6c` | Traces the request in the log; the API creates one when it is left out |

#### Path Parameters

| Name | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `bookId` | integer, 1 or more | Yes | Number that identifies the book. Anything else in its place is refused with LIB-4041 | `1` |

#### Query Parameters

N/A – because the operation has none.

#### Request Body Schema

N/A – because the operation has no body.

#### Example Request

```
GET /library/v1/books/1 HTTP/1.1
Host: 127.0.0.1:8000
```

#### cURL Example

```bash
curl "http://127.0.0.1:8000/library/v1/books/1"
```

### Endpoint: `PUT /books/{bookId}`

#### Headers

| Header | Required | Example | Description |
| --- | --- | --- | --- |
| `Authorization` | No | – | Not used: no sign-in (DEC-06). The caller is the librarian |
| `Content-Type` | Yes | `application/json` | Request format; any other is refused with LIB-4000 |
| `X-Correlation-ID` | No | `3f2b6c1e-9a4d-4e2b-8c71-1d2e3f4a5b6c` | Traces the request in the log; the API creates one when it is left out |

#### Path Parameters

| Name | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `bookId` | integer, 1 or more | Yes | Number that identifies the book. Checked before the details; a book that isn't recorded is refused with LIB-4041 | `1` |

#### Query Parameters

N/A – because the operation has none.

#### Request Body Schema

Schema `BookRequest`, with the same fields, constraints and checking rules as `POST /books`. All five details are sent and replace the recorded ones. The duplicate check leaves out the book being updated, so a book can keep its own ISBN (AC-04).

#### Example Request

```
PUT /library/v1/books/1 HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json
```

```json
{
  "title": "Physics Basics",
  "author": "Author 1",
  "isbn": "978-0-306-40615-7",
  "category": "Science",
  "numberOfCopies": 0
}
```

#### cURL Example

```bash
curl -X PUT "http://127.0.0.1:8000/library/v1/books/1" \
  -H "Content-Type: application/json" \
  -d '{ "title": "Physics Basics", "author": "Author 1", "isbn": "978-0-306-40615-7", "category": "Science", "numberOfCopies": 0 }'
```

---

## 4. Expected Response

### Endpoint: `GET /books`

| Attribute | Value |
| --- | --- |
| **Success Status Code** | 200 OK |
| **Content-Type** | `application/json` |
| **Response Headers** | `X-Correlation-ID` |

#### Response Body Schema

Schema `BookListResponse`.

| Field | Type | Description |
| --- | --- | --- |
| `books` | array of `Book`, up to 20 | Books on this page, in title order; empty when none match (AC-06, AC-07, AC-08) |
| `books[].bookId` | integer | Number that identifies the book |
| `books[].title` | string | Title (AC-06) |
| `books[].author` | string | Author (AC-06) |
| `books[].isbn` | string | ISBN as the librarian typed it (AC-06) |
| `books[].category` | string (enum, BR-04) | Category (AC-06) |
| `books[].numberOfCopies` | integer | Total copies, 0 included (AC-06, DEC-03) |
| `pageNumber` | integer | Page returned |
| `totalPages` | integer | Pages for this search; 0 when none match |
| `totalMatchingBooks` | integer | Books that match on all pages (AC-06, AC-08) |

#### Example Success Response – `200 OK`

```json
{
  "books": [
    {
      "bookId": 3,
      "title": "History of Physics",
      "author": "Author 1",
      "isbn": "978-0-14-044913-6",
      "category": "History",
      "numberOfCopies": 3
    }
  ],
  "pageNumber": 1,
  "totalPages": 1,
  "totalMatchingBooks": 1
}
```

### Endpoint: `POST /books`

| Attribute | Value |
| --- | --- |
| **Success Status Code** | 201 Created |
| **Content-Type** | `application/json` |
| **Response Headers** | `X-Correlation-ID`, `Location` |

#### Response Body Schema

Schema `BookResponse`, also returned by `GET /books/{bookId}` and `PUT /books/{bookId}`.

| Field | Type | Description |
| --- | --- | --- |
| `bookId` | integer | Number that identifies the book, set by the API |
| `title` | string | Title (AC-01, AC-09) |
| `author` | string | Author (AC-01, AC-09) |
| `isbn` | string | ISBN as the librarian typed it (AC-01, AC-09) |
| `category` | string (enum, BR-04) | Category (AC-01, AC-09) |
| `numberOfCopies` | integer | Total copies (AC-01, AC-05, AC-09) |

#### Example Success Response – `201 Created`

```json
{
  "bookId": 1,
  "title": "Physics Basics",
  "author": "Author 1",
  "isbn": "978-0-306-40615-7",
  "category": "Science",
  "numberOfCopies": 5
}
```

### Endpoint: `GET /books/{bookId}`

| Attribute | Value |
| --- | --- |
| **Success Status Code** | 200 OK |
| **Content-Type** | `application/json` |
| **Response Headers** | `X-Correlation-ID` |

#### Response Body Schema

Schema `BookResponse`, as for `POST /books`.

#### Example Success Response – `200 OK`

```json
{
  "bookId": 1,
  "title": "Physics Basics",
  "author": "Author 1",
  "isbn": "978-0-306-40615-7",
  "category": "Science",
  "numberOfCopies": 5
}
```

### Endpoint: `PUT /books/{bookId}`

| Attribute | Value |
| --- | --- |
| **Success Status Code** | 200 OK |
| **Content-Type** | `application/json` |
| **Response Headers** | `X-Correlation-ID` |

#### Response Body Schema

Schema `BookResponse`, as for `POST /books`, with the details now recorded.

#### Example Success Response – `200 OK`

```json
{
  "bookId": 1,
  "title": "Physics Basics",
  "author": "Author 1",
  "isbn": "978-0-306-40615-7",
  "category": "Science",
  "numberOfCopies": 0
}
```

---

## 5. Error Codes

#### Standard Error Response Format

Schema `ErrorResponse`. Every refusal and failure uses this shape, including those raised by the framework itself.

```json
{
  "problems": [
    { "code": "LIB-4001", "message": "Title is required", "fieldName": "title" },
    { "code": "LIB-4006", "message": "ISBN is not valid", "fieldName": "isbn" },
    { "code": "LIB-40011", "message": "Copies can't be negative", "fieldName": "numberOfCopies" }
  ],
  "correlationId": "3f2b6c1e-9a4d-4e2b-8c71-1d2e3f4a5b6c",
  "occurredAt": "2026-12-22T10:15:30Z"
}
```

`fieldName` is null when the problem isn't about one field. When problems are mixed, the status is `400`; it is `409` only when the duplicate is the only problem.

#### Error Code Reference

| HTTP Status | Error Code | Message | Cause | Consumer Action |
| --- | --- | --- | --- | --- |
| `400` | `LIB-4000` | The request can't be read | AC-13: malformed JSON, a wrong content type, an unknown field, or a query parameter that isn't allowed. The screens never send this | Fix the request |
| `400` | `LIB-4001` | Title is required | AC-02 title missing or only spaces, AC-03 (BR-01) | Correct the title; what was typed is kept |
| `400` | `LIB-4002` | Title can be at most 200 characters | AC-02 title too long (Q-07) | Correct the title; what was typed is kept |
| `400` | `LIB-4003` | Author is required | AC-02 author missing or only spaces (BR-01) | Correct the author; what was typed is kept |
| `400` | `LIB-4004` | Author can be at most 200 characters | AC-02 author too long (Q-07) | Correct the author; what was typed is kept |
| `400` | `LIB-4005` | ISBN is required | AC-02 ISBN missing (BR-01) | Correct the ISBN; what was typed is kept |
| `400` | `LIB-4006` | ISBN is not valid | AC-02 wrong check digit or length, AC-03 (BR-07) | Correct the ISBN; what was typed is kept |
| `400` | `LIB-4007` | Category is required | AC-02 category missing (BR-01) | Choose a category; what was typed is kept |
| `400` | `LIB-4008` | Category must be one from the list | AC-02 unlisted category (BR-04) | Choose a category; what was typed is kept |
| `400` | `LIB-4009` | Number of copies is required | AC-02 copies missing (BR-01) | Correct the copies; what was typed is kept |
| `400` | `LIB-40010` | Copies can be at most 9,999 | AC-02 too many copies (BR-03, Q-07) | Correct the copies; what was typed is kept |
| `400` | `LIB-40011` | Copies can't be negative | AC-02 negative copies, AC-03 (BR-03) | Correct the copies; what was typed is kept |
| `400` | `LIB-40012` | Copies must be a whole number | AC-02 not a whole number (BR-03) | Correct the copies; what was typed is kept |
| `404` | `LIB-4041` | This book is not recorded | AC-12: the `bookId` doesn't exist. Books are never deleted, so it happens only with a wrong address | Go back to the book list |
| `409` | `LIB-4091` | A book with this ISBN is already recorded | AC-04 (BR-02, Q-05) | Correct the ISBN; what was typed is kept |
| `500` | `LIB-5001` | Something went wrong. Try again | AC-11, unexpected failure | Try again; what was typed is kept |
| `503` | `LIB-5031` | Book records are unavailable. Try again | AC-11, the database can't be reached or doesn't answer within 5 seconds | Try again; what was typed is kept |

A refused or failed save changes nothing: each save is one transaction (AC-02, AC-04, AC-11, AC-12, AC-13).

---

## 6. Data Model

### Table: `books`

| Attribute | Details |
| --- | --- |
| **Purpose** | One row for each recorded book |
| **New / Existing** | New |
| **Keys** | Primary key `bookId` |
| **Indexes** | Unique on `isbnForComparison`: the database itself guarantees BR-02, even when two saves arrive together (AC-04). `titleForSearch, bookId` for title order (FR-03, AC-06, AC-10) |

#### Attributes

| Attribute | Type | Required | Description | Source |
| --- | --- | --- | --- | --- |
| `bookId` | integer, rising automatically | Yes | Identifies the book; also gives the order in which books were added | FR-01, FR-05, DD-06 |
| `title` | string, up to 200 | Yes | Title as typed, without spaces around it | FR-01, BR-01, Q-07 |
| `titleForSearch` | string | Yes | Title in one letter case, for search and order in any alphabet | FR-03, FR-04, Q-02 |
| `author` | string, up to 200 | Yes | Author as typed, without spaces around it | FR-01, BR-01, Q-07 |
| `authorForSearch` | string | Yes | Author in one letter case, for search | FR-04, Q-02 |
| `isbn` | string | Yes | ISBN as typed, without spaces around it | FR-01, BR-01 |
| `isbnForSearch` | string | Yes | ISBN without spaces and hyphens, in one letter case | FR-04, Q-06 |
| `isbnForComparison` | string, 13 digits | Yes | The 13-digit form; unique | BR-02, Q-05 |
| `category` | string (enum) | Yes | One of the nine categories | BR-04 |
| `numberOfCopies` | integer, 0–9999 | Yes | Total copies | BR-03 |
| `createdAt` | date-time (UTC) | Yes | When the book was added | FR-01, § 8 Audit Trail |
| `updatedAt` | date-time (UTC) | Yes | When the book was last saved | FR-02, § 8 Audit Trail |

No operation removes a row (BR-05).

---

## 7. Consumers and Provider

### Provider

| Attribute | Details |
| --- | --- |
| **Providing System / Service** | Library Books API |
| **Owning Team** | – |
| **Downstream Dependencies** | None. The database is a file on the same computer |
| **Support Contact / On-call** | – |

### Resources

N/A – because the system runs only locally (DD-04).

### Consumers

| Consumer System | Persona | Owning Team | Use Case | Endpoints Used | Expected Volume | Client ID (Prod) | Client ID (Non-prod) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Library book screens | Librarian | – | Add, update, list, search and review books | `GET /books`, `POST /books`, `GET /books/{bookId}`, `PUT /books/{bookId}` | – | – | – |

### Integration Flow

```mermaid
flowchart LR
    BookScreens["Library book screens"] -->|"GET, POST or PUT books"| BooksApi["Library Books API"]
    BooksApi -->|"read or save"| BooksTable["books table in SQLite"]
    BooksApi -->|"200 or 201 with books"| BookScreens
    BooksApi -.->|"400, 404 or 409 with problems"| BookScreens
    BooksApi -.->|"500 or 503 unavailable"| BookScreens
```

### Service Levels

| Metric | Target |
| --- | --- |
| **Availability** | – |
| **Response Time (p95)** | With 10,000 books, the list and any search are on screen within 2 seconds (AC-10) |
| **Support Hours** | – |

---

## 8. Logging and Monitoring

### Log Points

| # | Log Point | What to Log | Log Level | Destination |
| --- | --- | --- | --- | --- |
| 1 | **Request In** | Correlation ID, method, path without the search text, timestamp | INFO | Local log file |
| 2 | **Request Validation** | LIB-4000, LIB-4001, LIB-4002, LIB-4003, LIB-4004, LIB-4005, LIB-4006, LIB-4007, LIB-4008, LIB-4009, LIB-40010, LIB-40011, LIB-40012, each with its field name; never what was typed | WARN | Local log file |
| 3 | **Business Logic – Key Steps** | Book added, book updated, each with its `bookId` | INFO | Local log file |
| 4 | **Business Logic – Refusals** | LIB-4041, LIB-4091 | WARN | Local log file |
| 5 | **Database Operations** | LIB-5031 with the cause and how long it took | ERROR | Local log file |
| 6 | **Exception Handling** | LIB-5001 with the exception type and stack trace | ERROR | Local log file |
| 7 | **Response Out** | Correlation ID, status code, duration | INFO | Local log file |
| 8 | **Audit Trail** | Add or update, `bookId`, names of the changed fields, time, actor `librarian` (not identified: no sign-in, DEC-06) | INFO | Local log file |

### Mandatory Fields in Every Log Entry

| Field | Description |
| --- | --- |
| `timestamp` | ISO 8601, UTC |
| `level` | INFO / WARN / ERROR |
| `correlationId` | Same ID for everything logged for one request |
| `service` | `library-books-api` |
| `environment` | `local` |
| `clientId` | `not-identified`, because there is no sign-in (DEC-06) |
| `endpoint` | Method + path |
| `statusCode` | HTTP status returned, once known |
| `durationMs` | Processing time, once known |
| `message` | Human-readable description |

### Must NOT Be Logged

- Passwords, access tokens, API keys, or secrets
- Author names and search text
- Full request or response bodies

### Tooling and Retention

| Item | Details |
| --- | --- |
| **Log Aggregation** | None: one JSON entry a line in a local log file |
| **Tracing / APM** | None: `correlationId` traces a request |
| **Retention Period** | Until the person running it deletes the file |

### Metrics and Alarms

N/A – because the system isn't deployed (DD-04).

---

## 9. Third-Party APIs

N/A – because the unit calls no third-party API.

---

## 10. Security

| Area | Details |
| --- | --- |
| **Authorization** | No sign-in or roles (DEC-06). The API accepts connections only on `127.0.0.1`, so only the same computer can call it (BR-06). Browsers may call it only from `http://127.0.0.1:5173`, so other websites open on that computer can't use it |
| **Sensitive Data** | None. Author names are public book information and are kept out of the log |
| **Secrets** | None |

---

## 11. Constraints and Assumptions

| Type | Area | Statement | Confirmed By |
| --- | --- | --- | --- |
| Constraint | Technology | Python with FastAPI; SQLite database in one local file | @ArunVijay-VS, 2026-12-22 |
| Constraint | Technology | SQLite allows one save at a time. A second save waits up to 5 seconds, then fails with LIB-5031 | @ArunVijay-VS, 2026-12-22 |
| Constraint | Error handling | FastAPI's own error format must be replaced by the one in § 5, for every error | @ArunVijay-VS, 2026-12-22 |
| Constraint | Integration | The API must not be opened to other computers until sign-in is added (BR-06) | @ArunVijay-VS, 2026-12-22 |

---

## 12. Test Access

| Option | Base URL | How to Get Access | Test Data |
| --- | --- | --- | --- |
| Local | `http://127.0.0.1:8000/library/v1` | Run the API on the same computer; no sign-in | Books 1 to 3 in requirements.md, added through `POST /books` |

---

## 13. Design Decisions

| ID | Decision | Reason | Decided By | Date |
| --- | --- | --- | --- | --- |
| DD-01 | Python with FastAPI, and SQLite with one table, `books` | Nothing to install for local use, and enough for 10,000 books | @ArunVijay-VS | 2026-12-22 |
| DD-02 | When two librarians save the same book, the later save replaces the earlier one without a warning | The requirements don't ask for a warning | @ArunVijay-VS | 2026-12-22 |
| DD-03 | When two saves with the same ISBN arrive together, one is saved and the other is refused with LIB-4091, guaranteed by the database | A check before saving could let both through | @ArunVijay-VS | 2026-12-22 |
| DD-04 | Runs only on the user's own computer; not deployed | No sign-in yet (BR-06) | @ArunVijay-VS | 2026-12-22 |
| DD-05 | Numbered pages instead of the standard's cursors | AC-06 opens page 3 directly | @ArunVijay-VS | 2026-12-22 |
| DD-06 | Title order ignores case; books with the same title are ordered by when they were added | The order never changes between pages | @ArunVijay-VS | 2026-12-22 |
| DD-07 | ISBNs are shown as typed and compared in 13-digit form | Keeps what the librarian recorded and still finds duplicates (Q-05) | @ArunVijay-VS | 2026-12-22 |
| DD-08 | Spaces around a title or author are removed | Keeps the order and limits correct | @ArunVijay-VS | 2026-12-22 |
| DD-09 | One error response lists every problem, a duplicate included | Q-08 asks for all problems at once | @ArunVijay-VS | 2026-12-22 |

---

## 14. OpenAPI Documentation

| Resource | Link |
| --- | --- |
| **OpenAPI Documentation** | [contracts/openapi.yaml](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/contracts/openapi.yaml) |
| **Source Repository** | [ArunVijay-VS/lib_management_mcp_api](https://github.com/ArunVijay-VS/lib_management_mcp_api) |
| **Postman Collection** | – |
| **Developer Portal** | – |

**OpenAPI Version:** 3.1.0

---

## 15. References

| Resource | Link |
| --- | --- |
| **OpenAPI Documentation** | [contracts/openapi.yaml](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/contracts/openapi.yaml) |
| **Source Repository** | [ArunVijay-VS/lib_management_mcp_api](https://github.com/ArunVijay-VS/lib_management_mcp_api) |
| **Postman Collection** | – |
| **Developer Portal** | – |
| **Intent / Requirements** | [intent.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/intent.md), [requirements.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/requirements.md) |
| **UI Design** | [ui-design.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/ui/ui-design.md) |
| **Codebase Analysis** | – |
| **Vendor Documentation** | – |
| **Dashboards** | – |
| **Runbook** | – |
| **Test Data Tool** | – |
| **REST Security Standard** | [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) |

---

## Change Log

| Version | Date | Author | Change Summary |
| --- | --- | --- | --- |
| `1.0.0` | 2026-12-22 | @ArunVijay-VS | Initial version |
| `1.1.0` | 2026-12-22 | @ArunVijay-VS | LIB-4041 and LIB-4000 trace to the new AC-12 and AC-13; no behaviour changed |

## Approvals

| Role | Name | Date | Status |
| --- | --- | --- | --- |
| API Architect | @ArunVijay-VS | 2026-12-22 | Approved |
| Security | – | – | Pending |
| Product Owner | – | – | Pending |
