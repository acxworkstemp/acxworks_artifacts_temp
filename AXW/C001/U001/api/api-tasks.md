# API Tasks — Manage Book Records

| | |
|---|---|
| **Project** | AXW — axworks3 |
| **Capability** | AXW-C001 — Features |
| **Unit** | AXW-C001-U001 — Manage Book Records |
| **Story** | As a librarian, I want to add, update, view and search book records, so that I can quickly locate a book, review its information and update it when needed, while the library's records remain complete (requirements § 1) |
| **Type** | API + UI — the UI side is in ui-tasks.md |
| **Repo** | ArunVijay-VS/lib_management_mcp_api @ AXW-C001-U001-api · layout not recorded — Files name the component only |
| **Depends on units** | None |
| **Built from** | [requirements.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/947614d97e496da572b653659e91a523f855e605/AXW/C001/U001/requirements.md) (947614d) · [api-design.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/2f182804c816ab85a5eb6fe8c8bafcd46609552d/AXW/C001/U001/api/api-design.md) (v1.1.0) · [contracts/openapi.yaml](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/9b2e4b6b0754a8ff07f7929f0a7ab49f31ad07a4/AXW/C001/U001/contracts/openapi.yaml) (9b2e4b6) |
| **Status** | Approved |
| **Approved by** | @ArunVijay-VS, 2026-12-22 |

## Summary

Four operations that add, update, list, search and review books, for the librarian's screens on the same computer.
10 development tasks in 6 stages. Nothing blocked.
Size: warning — 20 development tasks across both files, 17 error codes and 43 decision-table rows; kept as one unit by @ArunVijay-VS.

> **How to read this.** Work the phases in order. In Development, each task is one commit with two subtasks to
> tick: Build and Unit test. Tasks in the same stage can run in parallel. Code review and Shoulder check are done
> once, for the whole unit.

## Build order

| Stage | Tasks |
|---|---|
| 1 | B01 · B02 |
| 2 | B03 · B04 |
| 3 | B05 · B06 · B07 |
| 4 | B08 |
| 5 | B09 |
| 6 | B10 |

## Error codes

| Code | Status | When | Message |
|---|---|---|---|
| `LIB-4000` | 400 | AC-13: malformed JSON, a wrong content type, an unknown field, or a query parameter that isn't allowed. The screens never send this | "The request can't be read" |
| `LIB-4001` | 400 | AC-02 title missing or only spaces, AC-03 (BR-01) | "Title is required" |
| `LIB-4002` | 400 | AC-02 title too long (Q-07) | "Title can be at most 200 characters" |
| `LIB-4003` | 400 | AC-02 author missing or only spaces (BR-01) | "Author is required" |
| `LIB-4004` | 400 | AC-02 author too long (Q-07) | "Author can be at most 200 characters" |
| `LIB-4005` | 400 | AC-02 ISBN missing (BR-01) | "ISBN is required" |
| `LIB-4006` | 400 | AC-02 wrong check digit or length, AC-03 (BR-07) | "ISBN is not valid" |
| `LIB-4007` | 400 | AC-02 category missing (BR-01) | "Category is required" |
| `LIB-4008` | 400 | AC-02 unlisted category (BR-04) | "Category must be one from the list" |
| `LIB-4009` | 400 | AC-02 copies missing (BR-01) | "Number of copies is required" |
| `LIB-40010` | 400 | AC-02 too many copies (BR-03, Q-07) | "Copies can be at most 9,999" |
| `LIB-40011` | 400 | AC-02 negative copies, AC-03 (BR-03) | "Copies can't be negative" |
| `LIB-40012` | 400 | AC-02 not a whole number (BR-03) | "Copies must be a whole number" |
| `LIB-4041` | 404 | AC-12: the `bookId` doesn't exist. Books are never deleted, so it happens only with a wrong address | "This book is not recorded" |
| `LIB-4091` | 409 | AC-04 (BR-02, Q-05) | "A book with this ISBN is already recorded" |
| `LIB-5001` | 500 | AC-11, unexpected failure | "Something went wrong. Try again" |
| `LIB-5031` | 503 | AC-11, the database can't be reached or doesn't answer within 5 seconds | "Book records are unavailable. Try again" |

## Not needed for this unit

- Authentication and roles — none, there is no sign-in yet (API § 1, § 10).
- Rate limit — none (API § 1).
- Idempotency key — none; the duplicate check stops a book being added twice (API § 1).
- Third-party APIs — N/A (API § 9).
- Metrics and alarms — N/A, the system isn't deployed (API § 8).

## 1 · Development

#### B01 Serve the contract's types and error shape on this computer only
**Depends on:** none
**Covers:** FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, BR-06
**Source:** contracts/openapi.yaml § components · API § 2 Base URLs, § 5, § 10, § 11
**Files:** the API's entry point; its request, response and error types

- [ ] **Build**
  - Python with FastAPI, served at `http://127.0.0.1:8000/library/v1`.
  - Accepts connections on `127.0.0.1` only (BR-06).
  - Browsers may call it only from `http://127.0.0.1:5173`.
  - Types match the contract by name and field: `BookRequest`, `Book`, `BookResponse`, `BookListResponse`, `BookCategory`, `ProblemDetail`, `ErrorResponse`.
  - Every refusal and failure is an `ErrorResponse`: `problems` (each `code`, `message`, `fieldName`), `correlationId`, `occurredAt` in UTC. FastAPI's own error format is never returned.
  - `fieldName` is null when a problem isn't about one field.
  - `X-Correlation-ID` is taken from the request, or created when it is left out, and returned on every response.
- [ ] **Unit test** — tests of the entry point and types
  - BR-06: the configured address is `127.0.0.1`; a browser request from another origin gets no permission.
  - Each type accepts the contract's examples (FR-01, FR-02, FR-03, FR-04, FR-05, FR-06).
  - A correlation ID that is sent comes back; one is created when none is sent.

#### B02 Recognise a valid ISBN and its 13-digit form
**Depends on:** none
**Covers:** FR-06, BR-02, BR-07
**Source:** API § 3 Checking rules
**Files:** the ISBN rules

- [ ] **Build**
  - Spaces and hyphens are ignored.
  - Valid when 13 digits have a correct ISBN-13 check digit.
  - Valid when 10 characters have a correct ISBN-10 check digit; the last may be `X` or `x`, meaning 10.
  - Anything else is not valid.
  - The 13-digit form of a 10-character ISBN is 978, its first nine digits, then a new check digit.
  - The 13-digit form of a 13-digit ISBN is its digits.
- [ ] **Unit test** — tests of the ISBN rules

  | Input | Valid | 13-digit form | Covers |
  |---|---|---|---|
  | 978-0-306-40615-7 | Yes | 9780306406157 | BR-07 |
  | 978 0 306 40615 7 | Yes | 9780306406157 | BR-02 |
  | 0-306-40615-2 | Yes | 9780306406157 | BR-02, FR-06 |
  | 0-8044-2957-X, and with `x` | Yes | the same for both | BR-07 |
  | 978-0-306-40615-8 | No | — | BR-07 |
  | 978030640615 | No | — | BR-07 |

#### B03 Store books in the `books` table
**Depends on:** B01, B02
**Covers:** FR-01, FR-02, FR-03, BR-02, BR-05
**Source:** API § 6, § 11
**Files:** the `books` table and its data access

- [ ] **Build**
  - SQLite, in one local file.
  - `bookId` (primary key, rising automatically), `title` and `author` (up to 200), `isbn` as typed without spaces around it, `category` (one of the nine), `numberOfCopies` (0–9999), `createdAt` and `updatedAt` (UTC). All are required.
  - `titleForSearch` and `authorForSearch`: the text in one letter case, for any alphabet.
  - `isbnForSearch`: the ISBN without spaces and hyphens, in one letter case.
  - `isbnForComparison`: the 13-digit form (B02), unique, guaranteed by the database (BR-02).
  - An index on `titleForSearch`, then `bookId`.
  - Each save is one transaction, and waits up to 5 seconds for another save to finish.
  - Never offer a way to remove a row (BR-05).
- [ ] **Unit test** — tests of the data access
  - FR-01, FR-02, FR-03: a saved book is read back with the same details; an update changes `updatedAt`, not `createdAt` or `bookId`.
  - BR-02: storing a second row with the same `isbnForComparison` is refused by the database.
  - BR-05: the data access has no delete.

#### B04 Name every problem in a book's details
**Depends on:** B01, B02
**Covers:** FR-06, AC-02, AC-03, BR-01, BR-03, BR-04, BR-07, LIB-4001, LIB-4002, LIB-4003, LIB-4004, LIB-4005, LIB-4006, LIB-4007, LIB-4008, LIB-4009, LIB-40010, LIB-40011, LIB-40012
**Source:** API § 3 Request Body Schema and Checking rules, § 5
**Files:** the book details check

- [ ] **Build**
  - A detail that is left out, null, empty or only spaces is missing.
  - `title`: spaces around it removed; missing → `LIB-4001`; over 200 characters → `LIB-4002`.
  - `author`: spaces around it removed; missing → `LIB-4003`; over 200 characters → `LIB-4004`.
  - `isbn`: missing → `LIB-4005`; not valid (B02) → `LIB-4006`.
  - `category`: missing → `LIB-4007`; not Fiction, Non-Fiction, Science, Technology, History, Biography, Children, Reference or Other → `LIB-4008`.
  - `numberOfCopies`, in this order: missing → `LIB-4009`; not a whole number, text included → `LIB-40012`; below 0 → `LIB-40011`; above 9999 → `LIB-40010`.
  - Every field is checked; at most one problem each, in the order title, author, isbn, category, numberOfCopies.
  - The problems make a 400 reply.
- [ ] **Unit test** — tests of the book details check — **Given** every other detail is valid, **when** the details are checked (AC-02):

  | Detail | Input | Result | Covers |
  |---|---|---|---|
  | title | 200 characters | Accepted | AC-02/Longest title |
  | author | 200 characters | Accepted | AC-02/Longest author |
  | isbn | 978-0-306-40615-7 | Accepted | AC-02/Valid 13-digit ISBN |
  | isbn | 0-8044-2957-X | Accepted | AC-02/Valid 10-character ISBN ending in X |
  | category | History | Accepted | AC-02/Listed category |
  | numberOfCopies | 0 | Accepted | AC-02/Fewest copies |
  | numberOfCopies | 9999 | Accepted | AC-02/Most copies |

  **Refused** — each returns 400 and its code, with its `fieldName`.

  | Detail | Input | Code | Covers |
  |---|---|---|---|
  | title | 201 characters | `LIB-4002` | AC-02/Title too long |
  | title | empty | `LIB-4001` | AC-02/Title missing, BR-01 |
  | title | 3 spaces | `LIB-4001` | AC-02/Title only spaces, BR-01 |
  | author | 201 characters | `LIB-4004` | AC-02/Author too long |
  | author | empty | `LIB-4003` | AC-02/Author missing, BR-01 |
  | author | 3 spaces | `LIB-4003` | AC-02/Author only spaces, BR-01 |
  | isbn | 978-0-306-40615-8 | `LIB-4006` | AC-02/Wrong check digit, BR-07 |
  | isbn | 978030640615 | `LIB-4006` | AC-02/Wrong length, BR-07 |
  | isbn | empty | `LIB-4005` | AC-02/ISBN missing, BR-01 |
  | category | Sci-Fi | `LIB-4008` | AC-02/Unlisted category, BR-04 |
  | category | none | `LIB-4007` | AC-02/Category missing, BR-01 |
  | numberOfCopies | 10000 | `LIB-40010` | AC-02/Too many copies, BR-03 |
  | numberOfCopies | -1 | `LIB-40011` | AC-02/Negative copies, BR-03 |
  | numberOfCopies | 2.5 | `LIB-40012` | AC-02/Not a whole number, BR-03 |
  | numberOfCopies | none | `LIB-4009` | AC-02/Copies missing, BR-01 |

  - AC-03, FR-06: empty title, ISBN 978-0-306-40615-8 and -1 copies → `LIB-4001`, `LIB-4006` and `LIB-40011` together, in that order.
  - 2.5 and -2.5 → `LIB-40012` only.

#### B05 Add a book
**Depends on:** B03, B04
**Covers:** FR-01, FR-06, AC-01, BR-02, LIB-4091
**Source:** API § 2–5 `POST /books`, § 13 DD-03, DD-09
**Files:** the add book operation

- [ ] **Build**
  - `POST /books` takes a `BookRequest` and checks its details (B04).
  - When the ISBN is valid, it is compared with every recorded book by its 13-digit form, even when other details have problems.
  - Same 13-digit form → `LIB-4091` with `fieldName` `isbn`, listed with any other problems.
  - The status is 409 when `LIB-4091` is the only problem, otherwise 400.
  - When two saves with the same ISBN arrive together, the one the database refuses gets 409 `LIB-4091`.
  - Accepted → saved, then 201 with a `BookResponse` and `Location` `/library/v1/books/{bookId}`.
  - A refused book is never saved, not even in part.
- [ ] **Unit test** — tests of the add book operation
  - AC-01, FR-01: Book 1 (Physics Basics, Author 1, 978-0-306-40615-7, Science, 5) isn't recorded; adding it → 201 with those details, and it is in the list.
  - FR-06, BR-02: empty author with a recorded ISBN → 400 with `LIB-4003` and `LIB-4091`; nothing saved.
  - Two saves of the same ISBN together → one 201, one 409 `LIB-4091`; one book recorded.
  - AC-02 and AC-03 cases: B04. AC-04 cases: B08.

#### B06 Get one book
**Depends on:** B03
**Covers:** FR-05, AC-09, LIB-4041
**Source:** API § 2–5 `GET /books/{bookId}`
**Files:** the get book operation

- [ ] **Build**
  - `GET /books/{bookId}` returns 200 with a `BookResponse`: `bookId`, `title`, `author`, `isbn` as typed, `category`, `numberOfCopies`.
  - No book has that `bookId`, or it isn't a whole number of 1 or more → 404 `LIB-4041`.
- [ ] **Unit test** — tests of the get book operation
  - AC-09, FR-05: Book 1 is recorded; opening it → 200 with its five details.
  - `bookId` `abc` or 0 → 404 `LIB-4041`.
  - AC-12 cases: B08.

#### B07 List and search books
**Depends on:** B03
**Covers:** FR-03, FR-04, AC-06, AC-07, AC-08, AC-10
**Source:** API § 2–4 `GET /books`, § 13 DD-05, DD-06
**Files:** the list books operation

- [ ] **Build**
  - `GET /books` returns 200 with a `BookListResponse`: up to 20 `books`, `pageNumber`, `totalPages`, `totalMatchingBooks`.
  - Order is title, ignoring case, then `bookId`.
  - `pageNumber` starts at 1 and is 1 when left out; a page after the last returns no books, with the same totals.
  - `searchText`, without spaces around it, matches any part of the title, author or ISBN, ignoring case. Empty means every book.
  - For the ISBN, spaces and hyphens are ignored; when nothing else is left in `searchText`, the ISBN isn't searched.
  - Every character is matched literally: `%` and `_` aren't wildcards.
  - `category` narrows the matches to that category; left out means every category.
  - With 10,000 books, a page is on screen within 2 seconds (AC-10).
- [ ] **Unit test** — tests of the list books operation — **Given** only Books 1, 2 and 3 of requirements § 4 Setup are recorded, **when** the list is searched (AC-08, FR-04):

  | `searchText` | `category` | Result | Covers |
  |---|---|---|---|
  | physics | any | Book 3, Book 1 | AC-08/Part of a title, different case |
  | AUTHOR 2 | any | Book 2 | AC-08/Author, different case |
  | 9780306 | any | Book 1 | AC-08/Part of an ISBN, typed without hyphens |
  | 978 0 14 | any | Book 3 | AC-08/Part of an ISBN, typed with spaces |
  | empty | History | Book 3, Book 2 | AC-08/Category only |
  | physics | History | Book 3 | AC-08/Text and category |
  | empty | any | Book 3, Book 1, Book 2 | AC-08/Neither |
  | chemistry | any | No books, total 0 | AC-08/No match |

  Every other list case:

  | Case | Given | When | Then | Covers |
  |---|---|---|---|---|
  | First page | 45 books, Title 01 to Title 45 | page 1 | Title 01 to Title 20, total 45 | AC-06/First page, FR-03 |
  | Last page | The same 45 books | page 3 | Title 41 to Title 45, total 45 | AC-06/Last, part-filled page |
  | Nothing recorded | No books | page 1 | No books, total 0, 0 pages | AC-07 |
  | After the last page | The same 45 books | page 4 | No books, total 45, 3 pages | FR-03 |
  | Same title | Two books with one title | page 1 | The one added first comes first | FR-03 |
  | Literal characters | Books 1 to 3 | search `%`, then `-` | No books each time | FR-04 |
  | Many books | 10,000 books | page 1, then a search with a category | The right 20 books each time | AC-10 |

#### B08 Update a book
**Depends on:** B05, B06
**Covers:** FR-02, FR-06, AC-04, AC-05, AC-12, BR-02, BR-05, LIB-4041, LIB-4091
**Source:** API § 2–5 `PUT /books/{bookId}`, § 13 DD-02
**Files:** the update book operation

- [ ] **Build**
  - `PUT /books/{bookId}` takes a `BookRequest` and replaces all five details.
  - No book has that `bookId` → 404 `LIB-4041`, before the details are checked.
  - The details and the duplicate are checked as in B04 and B05, leaving out the book being updated.
  - Accepted → 200 with a `BookResponse` holding the new details; `bookId` stays the same.
  - When two updates of one book arrive, the later save replaces the earlier one.
  - A refused update changes nothing.
- [ ] **Unit test** — tests of the update book operation — **Given** only Books 1 and 2 are recorded, **when** the change is saved with every other detail valid (AC-04):

  | Change | ISBN | Result | Covers |
  |---|---|---|---|
  | Add a book | 978-0-14-044913-6 | 201 | AC-04/New ISBN |
  | Add Physics Basics by Author 1 | 978-0-14-044913-6 | 201 | AC-04/Same title and author, new ISBN |
  | Update Book 1's title | 978-0-306-40615-7 | 200 | AC-04/Its own ISBN |

  **Refused** — each returns 409 `LIB-4091`; no book is added or changed.

  | Change | ISBN | Covers |
  |---|---|---|
  | Add a book | 9780306406157 | AC-04/Same ISBN without hyphens, BR-02 |
  | Add a book | 978 0 306 40615 7 | AC-04/Same ISBN with spaces, BR-02 |
  | Add a book | 0-306-40615-2 | AC-04/10-character form of a recorded ISBN, BR-02 |
  | Update Book 2 | 978-0-306-40615-7 | AC-04/Another book's ISBN, BR-02, FR-06 |

  - AC-05, FR-02, BR-05: Book 1 has 5 copies; saving it with 0 → 200, 0 copies, other details unchanged, still in the list.
  - AC-12: opening, then updating, a `bookId` that isn't recorded → 404 `LIB-4041` each time; nothing changed.

#### B09 Answer unreadable requests and failures
**Depends on:** B05, B06, B07, B08
**Covers:** FR-01, FR-02, FR-03, FR-04, FR-05, AC-11, AC-13, LIB-4000, LIB-5001, LIB-5031
**Source:** API § 5, § 11
**Files:** the API's error handling

- [ ] **Build**
  - Malformed JSON, or a content type other than `application/json` → 400 `LIB-4000`.
  - A field that isn't in `BookRequest` → 400 `LIB-4000`.
  - A `pageNumber` that isn't a whole number of 1 or more, or a `category` in the address that isn't one of the nine → 400 `LIB-4000`.
  - The database can't be reached, or doesn't answer within 5 seconds → 503 `LIB-5031`.
  - Any other failure → 500 `LIB-5001`; the reply never shows its cause.
  - Nothing is added or changed in any of these cases.
- [ ] **Unit test** — tests of the error handling

  | Case | Given | When | Then | Covers |
  |---|---|---|---|---|
  | Loading | The database can't be reached | List, search, open a book | 503 `LIB-5031` each time | AC-11/Loading, FR-03, FR-04, FR-05 |
  | Saving | The database can't be reached | Add, update | 503 `LIB-5031`; nothing changed | AC-11/Saving, FR-01, FR-02 |
  | Database busy | Another save holds the database for over 5 seconds | Add | 503 `LIB-5031`; nothing saved | AC-11/Saving |
  | Unexpected failure | An operation fails unexpectedly | Each operation | 500 `LIB-5001`; no cause shown | AC-11 |
  | Malformed request | — | Add and update with malformed JSON, another content type, an unknown field | 400 `LIB-4000`; nothing changed | AC-13 |
  | Address not accepted | — | List with `pageNumber` 0 or `abc`, `category` Sci-Fi | 400 `LIB-4000` | AC-13 |

#### B10 Log every request, refusal and change
**Depends on:** B09
**Covers:** FR-01, FR-02, FR-03, FR-04, FR-05, FR-06
**Source:** API § 8
**Files:** the API's logging

- [ ] **Build**
  - One JSON entry a line in a local log file, each with `timestamp` (UTC), `level`, `correlationId`, `service` `library-books-api`, `environment` `local`, `clientId` `not-identified`, `endpoint`, `statusCode` and `durationMs` once known, and `message`.
  - INFO: request in, with the method and path without the search text; response out, with the status and duration.
  - WARN: `LIB-4000` to `LIB-4009` and `LIB-40010` to `LIB-40012`, each with its field name; `LIB-4041`; `LIB-4091`.
  - ERROR: `LIB-5031` with its cause and how long it took; `LIB-5001` with the exception type and stack trace.
  - INFO: book added or book updated, with its `bookId`.
  - Audit, INFO: add or update, `bookId`, names of the changed fields, time, actor `librarian`.
  - Never log author names, search text, what was typed in a refused field, full request or response bodies, or secrets.
- [ ] **Unit test** — tests of the logging
  - Each level in Build → one entry with its code and every mandatory field (FR-03, FR-04, FR-05, FR-06).
  - Add, then update the copies (FR-01, FR-02) → an audit entry each; the second names `numberOfCopies` only.
  - A search for "Author 2" and a refused book → neither text appears in the log.

## 2 · Unit test

- [ ] The full unit-test suite passes in one run.
- [ ] Every AC and decision-table row in Coverage has a passing unit test.

## 3 · Code review

| # | Check | Source | ✓ |
|---|---|---|---|
| 1 | Every operation matches its method, path, request and response | API § 2–4 · contracts/openapi.yaml | [ ] |
| 2 | Every error code is produced with the exact code and status, nothing changed on a refusal | API § 5 | [ ] |
| 3 | The database itself guarantees that no two books share an ISBN | API § 6 | [ ] |
| 4 | The API accepts connections on `127.0.0.1` only, and browser calls only from `http://127.0.0.1:5173` | API § 10 | [ ] |
| 5 | Every log point is written at its level, with the mandatory fields | API § 8 | [ ] |
| 6 | Author names, search text and full bodies are never logged | API § 8 Must NOT Be Logged | [ ] |
| 7 | Every add and update is audited with the actor | API § 8 Audit Trail | [ ] |
| 8 | Nothing out of scope is built: no delete, loans, category maintenance or sign-in | requirements § 2 Out | [ ] |
| 9 | Every Development task has its unit tests in the same commit | § 1 | [ ] |

**Reviewed by:** — · **Date:** —

## 4 · Shoulder check (manual)

| AC | Show | Expect | ✓ |
|---|---|---|---|
| AC-01 Add a book | Add Book 1 with all five details | 201 with those details; it is in the list | [ ] |
| AC-02 Check each detail | Add a book with a title of 201 characters, then one of 200 | 400 `LIB-4002`, nothing saved; then 201 | [ ] |
| AC-03 Every problem together | Add a book with an empty title, ISBN 978-0-306-40615-8 and -1 copies | 400 with `LIB-4001`, `LIB-4006` and `LIB-40011` | [ ] |
| AC-04 Duplicates | With Book 1 recorded, add a book with ISBN 0-306-40615-2 | 409 `LIB-4091`, nothing saved | [ ] |
| AC-05 Update a book | Change Book 1's copies from 5 to 0 | 200 with 0 copies; still in the list | [ ] |
| AC-06 Pages | With 45 books, open pages 1 and 3 | Title 01 to 20, then Title 41 to 45; total 45 | [ ] |
| AC-07 No books | Open the list with no books recorded | No books, total 0 | [ ] |
| AC-08 Search | Search physics in History | Book 3 only, total 1 | [ ] |
| AC-09 Review a book | Open Book 1 | Its five details | [ ] |
| AC-10 Many books | With 10,000 books, open the list, then search with a category | Each reply arrives well within 2 seconds | [ ] |
| AC-11 Unavailable | Make the database unreachable; open the list, then add a book | 503 `LIB-5031` each time, nothing saved | [ ] |
| AC-12 Not recorded | Open, then update, book 999 | 404 `LIB-4041` each time | [ ] |
| AC-13 Unreadable request | Add a book with malformed JSON | 400 `LIB-4000`, nothing saved | [ ] |

**Checked by:** — · **With developer:** — · **Date:** —

## Coverage

| Requirement | Built by | Unit tested by | Shoulder check |
|---|---|---|---|
| FR-01 Add a book | B01, B03, B05, B09, B10 | B01, B03, B05, B09, B10 | — |
| FR-02 Update a book | B01, B03, B08, B09, B10 | B01, B03, B08, B09, B10 | — |
| FR-03 List every book | B01, B03, B07, B09, B10 | B01, B03, B07, B09, B10 | — |
| FR-04 Search and narrow | B01, B07, B09, B10 | B01, B07, B09, B10 | — |
| FR-05 Review a book | B01, B06, B09, B10 | B01, B06, B09, B10 | — |
| FR-06 Refuse and explain | B01, B02, B04, B05, B08, B10 | B01, B02, B04, B05, B08, B10 | — |
| AC-01 Add a book | B05 | B05 | ✓ |
| AC-02 Check each detail | B04 | B04 | ✓ |
| AC-03 Name every problem together | B04 | B04 | ✓ |
| AC-04 Prevent duplicates | B08 | B08 | ✓ |
| AC-05 Update a book | B08 | B08 | ✓ |
| AC-06 List books in pages | B07 | B07 | ✓ |
| AC-07 No books recorded | B07 | B07 | ✓ |
| AC-08 Search and narrow the list | B07 | B07 | ✓ |
| AC-09 Review a book | B06 | B06 | ✓ |
| AC-10 Quick results with many books | B07 | B07 | ✓ |
| AC-11 System unavailable | B09 | B09 | ✓ |
| AC-12 Book not recorded | B08 | B08 | ✓ |
| AC-13 Request that can't be read | B09 | B09 | ✓ |
| BR-01 All five details mandatory | B04 | B04 | — |
| BR-02 No duplicate ISBN | B02, B03, B05, B08 | B02, B03, B05, B08 | — |
| BR-03 Copies 0 to 9,999 | B04 | B04 | — |
| BR-04 One of nine categories | B04 | B04 | — |
| BR-05 Never deleted | B03, B08 | B03, B08 | — |
| BR-06 Local or test use only | B01 | B01 | — |
| BR-07 Valid ISBN | B02, B04 | B02, B04 | — |
| `LIB-4000` | B09 | B09 | — |
| `LIB-4001` | B04 | B04 | — |
| `LIB-4002` | B04 | B04 | — |
| `LIB-4003` | B04 | B04, B05 | — |
| `LIB-4004` | B04 | B04 | — |
| `LIB-4005` | B04 | B04 | — |
| `LIB-4006` | B04 | B04 | — |
| `LIB-4007` | B04 | B04 | — |
| `LIB-4008` | B04 | B04 | — |
| `LIB-4009` | B04 | B04 | — |
| `LIB-40010` | B04 | B04 | — |
| `LIB-40011` | B04 | B04 | — |
| `LIB-40012` | B04 | B04 | — |
| `LIB-4041` | B06, B08 | B06, B08 | — |
| `LIB-4091` | B05, B08 | B05, B08 | — |
| `LIB-5001` | B09 | B09 | — |
| `LIB-5031` | B09 | B09 | — |

Awaiting QA validation: contracts/openapi.yaml — every operation and error reply matches the contract · AC-10 and API § 7 — the list and any search on screen within 2 seconds with 10,000 books

All requirements built and unit tested ✓

## Change log

| Date | Change | By |
|---|---|---|
| 2026-12-22 | v1 — initial tasks, approved | @ArunVijay-VS |
