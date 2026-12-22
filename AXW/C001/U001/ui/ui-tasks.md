# UI Tasks — Manage Book Records

| | |
|---|---|
| **Project** | AXW — axworks3 |
| **Capability** | AXW-C001 — Features |
| **Unit** | AXW-C001-U001 — Manage Book Records |
| **Story** | As a librarian, I want to add, update, view and search book records, so that I can quickly locate a book, review its information and update it when needed, while the library's records remain complete (requirements § 1) |
| **Type** | API + UI — the API side is in api-tasks.md |
| **Repo** | ArunVijay-VS/lib_management_mcp_ui @ AXW-C001-U001-ui · layout not recorded — Files name the component only |
| **Depends on units** | None |
| **Built from** | [requirements.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/947614d97e496da572b653659e91a523f855e605/AXW/C001/U001/requirements.md) (947614d) · [ui-design.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/34a9b6da907ecef570b0713883daabd32e4e8513/AXW/C001/U001/ui/ui-design.md) (v1.1.0) · [api-design.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/2f182804c816ab85a5eb6fe8c8bafcd46609552d/AXW/C001/U001/api/api-design.md) (v1.1.0, this unit) · [contracts/screens.html](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/aadc8c927f679730aa8d1e9c22179d2e950ddac2/AXW/C001/U001/contracts/screens.html) (aadc8c9) |
| **Status** | Approved |
| **Approved by** | @ArunVijay-VS, 2026-12-22 |

## Summary

Three screens, Book list, Book details and Book form, where the librarian finds, reviews, adds and updates books.
10 development and 4 end-to-end tasks in 6 stages. Nothing blocked.
Size: warning — 20 development tasks across both files, 17 error codes and 43 decision-table rows; kept as one unit by @ArunVijay-VS.

> **How to read this.** Work the phases in order. Development tasks are one commit each, with Build and Unit test
> to tick; end-to-end tasks have Write and Run. Tasks in the same stage can run in parallel. Code review and
> Shoulder check are done once, for the whole unit.

## Build order

| Stage | Tasks |
|---|---|
| 1 | F01 · F02 · E01 |
| 2 | F03 · F04 |
| 3 | F05 · F06 · F07 |
| 4 | F08 |
| 5 | F09 · F10 |
| 6 | E02 · E03 · E04 |

## Error codes

As in api-tasks.md § Error codes.

## Not needed for this unit

- No Permission state — N/A, there is no sign-in and no actor is refused (UI § 5).
- Partial Data state — N/A, each response is complete or fails (UI § 5).
- Images, icons and animations — the screens use none (UI § 7).

## 1 · Development

#### F01 Call the Library Books API
**Depends on:** api-tasks B09
**Covers:** FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, AC-11
**Source:** UI § 5 Offline / Timeout, § 8 · API § 2–5
**Files:** the API client

- [ ] **Build**
  - React with Vite, in TypeScript, served at `http://127.0.0.1:5173`.
  - Calls `GET /books`, `GET /books/{bookId}`, `POST /books` and `PUT /books/{bookId}` at `http://127.0.0.1:8000/library/v1`.
  - Leaves out `searchText` and `category` when they are empty.
  - Returns the books, the list of problems, or "unavailable".
  - No connection, or no answer within 10 seconds → "unavailable", as for `LIB-5001`, `LIB-5031` and `LIB-4000`.
  - A reply to a request the librarian has since replaced or left is ignored.
- [ ] **Unit test** — tests of the API client
  - Each call → its method, path and fields.
  - No answer after 10 seconds → "unavailable"; a late reply changes nothing.

#### F02 Move between the three screens
**Depends on:** none
**Covers:** FR-01, FR-02, FR-03, FR-05, BR-06
**Source:** UI § 3, § 4 addresses, § 10 D-002, D-004
**Files:** the navigation; the screen texts

- [ ] **Build**
  - Opening the system shows the Book list, at `/books`.
  - Book details is at `/books/{bookId}`; Book form is at `/books/new` to add and `/books/{bookId}/edit` to update.
  - **Back to book list**, on Book details and Book form, returns to the last search and page.
  - Leaving Book form without saving loses what was typed, without a warning.
  - All text shown is English and kept in one place.
  - The screens are served on `127.0.0.1` only (BR-06).
- [ ] **Unit test** — tests of the navigation
  - Each address → its screen; the start address → Book list.
  - The configured address is `127.0.0.1` (BR-06).
  - **Back to book list** after a search on page 2 → the same search and page.

#### F03 Show and search the Book list
**Depends on:** F01, F02
**Covers:** FR-03, FR-04, AC-06, AC-08, AC-10
**Source:** UI § 4 Screen 1
**Files:** Book list

- [ ] **Build**
  - Heading "Books", and the link **Add book** to Book form.
  - Text field "Search by title, author or ISBN"; drop-down Category with "Any category", then the nine categories in the order of BR-04.
  - **Search**, or Enter in the text field, applies both together, from page 1.
  - The search text, category and page number are kept in the address, so reloading or going back shows the same results.
  - A category or page number in the address that isn't allowed is ignored: any category, page 1.
  - The total: "45 books", or "1 book".
  - A table in the API's order: Title, Author, ISBN, Category, Copies (right-aligned; 0 is shown as 0).
  - Each title is a link to its Book details.
- [ ] **Unit test** — tests of Book list
  - Opened from an address with a search → the fields hold it and the list matches it.
  - Changing the category without **Search** → no request.

#### F04 Show Book details
**Depends on:** F01, F02
**Covers:** FR-05, AC-09, AC-11, AC-12, BR-05, LIB-4041, LIB-5001, LIB-5031
**Source:** UI § 4 Screen 2, § 5, § 8
**Files:** Book details

- [ ] **Build**
  - The title as heading, then Title, Author, ISBN, Category and Number of copies.
  - The link **Update book** to Book form, and **Back to book list**.
  - Never show a way to delete the book (BR-05).
  - Straight after a save: "The book was saved", gone after leaving or reloading the screen.
  - Loading: "Loading book…".
  - On `LIB-4041`: its message, with **Back to book list**; focus on the message.
  - On `LIB-5001`, `LIB-5031` or unavailable: "Books couldn't be loaded. Try again." with **Try again**, which repeats the request; focus on the message.
- [ ] **Unit test** — tests of Book details
  - Each state in Build → shown as stated.
  - Reloaded after a save → no confirmation.

#### F05 Move through the pages of the Book list
**Depends on:** F03
**Covers:** FR-03, AC-06, AC-10
**Source:** UI § 4 Screen 1 Pages, Pagination, Filters and Sorting, § 5 Edge Cases
**Files:** the pages control of Book list

- [ ] **Build**
  - 20 books a page, with **Previous**, page numbers and **Next**; the current page is marked.
  - Changing the page keeps the search text and category.
  - **Previous** on the first page and **Next** on the last can't be used.
  - Hidden when there is one page or none.
  - With more than 7 pages: the first, the last, the current and its neighbours.
  - A page after the last: "No books on this page", with a link to page 1.
- [ ] **Unit test** — tests of the pages control
  - 1, 3, 7 and 500 pages, on the first, a middle and the last page → the numbers shown.

#### F06 Show the Book list loading, empty and unavailable
**Depends on:** F03
**Covers:** FR-03, FR-04, AC-07, AC-08, AC-11, AC-13, LIB-4000, LIB-5001, LIB-5031
**Source:** UI § 5, § 8
**Files:** Book list

- [ ] **Build**
  - Loading: "Loading books…"; earlier results stay visible but dimmed until the new ones arrive.
  - Total 0 with no search text and any category: "No books are recorded yet", with **Add book** available.
  - Total 0 with a search text or category: "No books match your search"; both stay as typed.
  - On `LIB-4000`, `LIB-5001`, `LIB-5031` or unavailable: "Books couldn't be loaded. Try again." with **Try again**, which repeats the request.
  - The search text and category stay after a failure; focus moves to the message.
- [ ] **Unit test** — tests of the Book list states
  - Each state in Build → shown as stated.
  - A search text of only spaces and total 0 → "No books are recorded yet".

#### F07 Add and update a book in Book form
**Depends on:** F01, F02, F04
**Covers:** FR-01, FR-02, AC-01, AC-05, AC-11, AC-12, BR-03, BR-04, LIB-4041, LIB-5001, LIB-5031
**Source:** UI § 4 Screen 3, § 5
**Files:** Book form

- [ ] **Build**
  - Heading "Add book" with empty fields, or "Update book" with the recorded details.
  - Title, Author, ISBN (hint "10 or 13 characters. Spaces and hyphens are allowed."), Category ("Choose a category", then the nine) and Number of copies (hint "A whole number from 0 to 9,999", number keypad on phones).
  - Long text is never cut off while typing.
  - Number of copies: 9999 and 9,999 are both sent as 9999; empty is sent as null; anything else that isn't a number is sent as typed.
  - **Save** sends `POST /books` or `PUT /books/{bookId}`. It never checks the details itself: the API names every problem together.
  - While saving, **Save** reads "Saving…" and the fields can't be changed; only one request is sent.
  - Accepted → Book details with the confirmation (F04).
  - Opening a book to update shows its loading, not recorded and unavailable states as in F04.
- [ ] **Unit test** — tests of Book form
  - Copies typed as 9,999 · 9999 · -1 · 2.5 · abc · empty → sent as 9999 · 9999 · -1 · 2.5 · "abc" · null.
  - **Save** pressed twice → one request.

#### F08 Explain a book that wasn't saved
**Depends on:** F07
**Covers:** FR-06, AC-02, AC-03, AC-04, AC-11, AC-12, AC-13, BR-01, BR-02, BR-03, BR-04, BR-07, LIB-4000, LIB-4001, LIB-4002, LIB-4003, LIB-4004, LIB-4005, LIB-4006, LIB-4007, LIB-4008, LIB-4009, LIB-40010, LIB-40011, LIB-40012, LIB-4041, LIB-4091, LIB-5001, LIB-5031
**Source:** UI § 4 Screen 3 Problem summary and Field problem, § 5, § 8
**Files:** Book form

- [ ] **Build**
  - On `LIB-4001` to `LIB-4009`, `LIB-40010` to `LIB-40012` and `LIB-4091`: a summary "The book wasn't saved. Correct the following:" lists every message, in the API's order.
  - Each message in the summary is a link that moves to its field.
  - Each message also shows under the field it names.
  - Focus moves to the summary.
  - On `LIB-4000`, `LIB-5001`, `LIB-5031` or unavailable: "The book couldn't be saved. Try again."; focus on the message.
  - On `LIB-4041`: its message, with **Back to book list**; focus on the message.
  - Everything typed is kept after a refusal or failure, except on `LIB-4041`.
  - Earlier messages go when **Save** is pressed again.
- [ ] **Unit test** — tests of the Book form messages
  - Each code in Build → its message in the summary and under its field.
  - One problem corrected and saved again → only the remaining ones are shown.

#### F09 Fit the screens to phones, tablets and desktops
**Depends on:** F04, F05, F06, F08
**Covers:** FR-01, FR-02, FR-03, FR-04, FR-05
**Source:** UI § 6, § 5 Edge Cases
**Files:** the styles of the three screens

- [ ] **Build**
  - Under 600px, Book list: each book is a card with labelled details; search text, category and **Search** are stacked; pages show **Previous**, "Page 1 of 3" and **Next**.
  - Under 600px, Book form: **Save** is full width.
  - 600–1023px, Book list: a table with all five columns, search controls on two lines.
  - 1024px and wider, Book list: a table with all five columns, search controls on one line.
  - Book details and Book form: one column at every width, at most 640px wide on desktops.
  - Titles and authors of 200 characters wrap; they are never cut off.
  - Nothing scrolls sideways at a width of 320px or at 200% zoom.
- [ ] **Unit test** — tests of the pages control and cards
  - The phone wording "Page 1 of 3" and each card label are in the page for their width.

#### F10 Make the screens accessible
**Depends on:** F04, F05, F06, F08
**Covers:** FR-01, FR-02, FR-03, FR-04, FR-05, FR-06
**Source:** UI § 7
**Files:** Book list, Book details, Book form

- [ ] **Build**
  - Standard links, buttons and fields; everything works by keyboard, and Enter searches or saves.
  - Focus moves to the heading on opening a screen, to the total or empty message after a search or page change, and to the confirmation after a save. The focus indicator is visible.
  - Every field has a visible label, and its hint and problem are linked to it.
  - Loading and saving are announced to screen readers.
  - Page links read "Page 2"; the current page is marked for screen readers too.
  - Cards on phones keep their table meaning for screen readers.
  - Text contrast is at least 4.5:1, controls 3:1; targets are at least 24 by 24 CSS pixels.
  - Problems and confirmations are always written in words, never shown by color alone.
- [ ] **Unit test** — tests of the three screens' accessibility
  - Each focus move and announcement in Build → happens as stated.
  - Each field with a problem → its problem is read with it.

## 2 · Unit test

- [ ] The full unit-test suite passes in one run.

## 3 · Code review

| # | Check | Source | ✓ |
|---|---|---|---|
| 1 | Every screen shows the content and components listed, as in the mock-up | UI § 4 · contracts/screens.html | [ ] |
| 2 | Every message is shown word for word, where the design says | UI § 4, § 5 · api-tasks.md § Error codes | [ ] |
| 3 | Every state is built for every screen | UI § 5 | [ ] |
| 4 | Every API call uses the operation, path and method in api-design.md | UI § 8 · API § 2 | [ ] |
| 5 | The screens never check the details themselves | UI § 4 Fields and Validation | [ ] |
| 6 | The layout matches each width | UI § 6 | [ ] |
| 7 | Every ticked accessibility item is met | UI § 7 | [ ] |
| 8 | Nothing out of scope is built: no delete, loans, category maintenance or sign-in; no mock-up controls | requirements § 2 Out | [ ] |
| 9 | Every Development task has its unit tests in the same commit | § 1 | [ ] |

**Reviewed by:** — · **Date:** —

## 4 · UI end-to-end

#### E01 End-to-end fixtures
**Depends on:** api-tasks B09
**Covers:** AC-01, AC-02, AC-03, AC-04, AC-05, AC-06, AC-07, AC-08, AC-09, AC-10, AC-11, AC-12, AC-13
**Source:** requirements § 4 Setup
**Files:** the end-to-end fixtures

- [ ] **Write**

  | Fixture | State | Used by |
  |---|---|---|
  | No books | Nothing recorded | AC-01, AC-02, AC-03, AC-07 |
  | Book 1 | Physics Basics · Author 1 · 978-0-306-40615-7 · Science · 5 | AC-05, AC-09, AC-12 |
  | Books 1 and 2 | Book 1, and World History · Author 2 · 0-8044-2957-X · History · 0 | AC-04 |
  | Books 1 to 3 | The above, and History of Physics · Author 1 · 978-0-14-044913-6 · History · 3 | AC-08 |
  | 45 books | Title 01 to Title 45, some with 0 copies | AC-06 |
  | 10,000 books | 10,000 books in all nine categories | AC-10 |
  | API replies | The API stubbed: unreachable, no answer, or a given code | AC-02, AC-11, AC-13 |

- [ ] **Run** — every end-to-end test starts from exactly these facts.

#### E02 End-to-end — Book list
**Depends on:** F09, F10, E01
**Covers:** FR-03, FR-04, AC-06, AC-07, AC-08, AC-10, AC-11, AC-13, LIB-4000, LIB-5001, LIB-5031
**Source:** UI § 4 Screen 1, § 5–7 · requirements § 4 AC-06, AC-07, AC-08, AC-10, AC-11, AC-13
**Files:** the Book list end-to-end tests

- [ ] **Write** — **Given** Books 1 to 3, **when** the librarian searches (AC-08):

  | Search text | Category | Shown | Covers |
  |---|---|---|---|
  | physics | Any category | Book 3, Book 1 · "2 books" | AC-08/Part of a title, different case |
  | AUTHOR 2 | Any category | Book 2 · "1 book" | AC-08/Author, different case |
  | 9780306 | Any category | Book 1 · "1 book" | AC-08/Part of an ISBN, typed without hyphens |
  | 978 0 14 | Any category | Book 3 · "1 book" | AC-08/Part of an ISBN, typed with spaces |
  | empty | History | Book 3, Book 2 · "2 books" | AC-08/Category only |
  | physics | History | Book 3 · "1 book" | AC-08/Text and category |
  | empty | Any category | Book 3, Book 1, Book 2 · "3 books" | AC-08/Neither |
  | chemistry | Any category | "No books match your search" | AC-08/No match |

  Every other case:

  | Case | Given | When | Then | Covers |
  |---|---|---|---|---|
  | First page | 45 books | Opens the list | Title 01 to Title 20 with all five details; "45 books" | AC-06/First page |
  | Last page | 45 books | Opens page 3 | Title 41 to Title 45; "45 books" | AC-06/Last, part-filled page |
  | Nothing recorded | No books | Opens the list | "No books are recorded yet" | AC-07 |
  | Many books, list | 10,000 books | Opens the list | The first page shows within 2 seconds | AC-10/List |
  | Many books, search | 10,000 books | Searches with a text and a category | The first matches show within 2 seconds | AC-10/Search |
  | Unavailable | API unreachable, no answer for 10 seconds, `LIB-5031`, `LIB-5001` | Opens the list, searches | "Books couldn't be loaded. Try again."; the search text stays; **Try again** works once the API answers | AC-11/Loading |
  | Unreadable request | API replies `LIB-4000` | Searches | "Books couldn't be loaded. Try again." | AC-13 |
  | Keyboard and focus | 45 books | Searches and changes page by keyboard only | Focus moves to the total each time | FR-04 |
  | Phone width | 45 books, 320px wide | Opens the list | Cards; nothing scrolls sideways | FR-03 |

- [ ] **Run** — all pass.

#### E03 End-to-end — Book details
**Depends on:** F09, F10, E01
**Covers:** FR-05, AC-09, AC-11, AC-12, BR-05, LIB-4041, LIB-5001, LIB-5031
**Source:** UI § 4 Screen 2, § 5–7 · requirements § 4 AC-09, AC-11, AC-12
**Files:** the Book details end-to-end tests

- [ ] **Write**

  | Case | Given | When | Then | Covers |
  |---|---|---|---|---|
  | Review a book | Book 1 | Opens it from the list | Its five details and **Update book**; no way to delete it | AC-09, BR-05 |
  | Not recorded | Book 1 | Opens book 999 | `LIB-4041`'s message and **Back to book list** | AC-12 |
  | Unavailable | Book 1; API replies `LIB-5031`, `LIB-5001` | Opens it | "Books couldn't be loaded. Try again."; **Try again** works once the API answers | AC-11/Loading |
  | Keyboard and focus | Book 1 | Opens it by keyboard only | Focus is on the heading | FR-05 |

- [ ] **Run** — all pass.

#### E04 End-to-end — Book form
**Depends on:** F09, F10, E01
**Covers:** FR-01, FR-02, FR-06, AC-01, AC-02, AC-03, AC-04, AC-05, AC-11, AC-12, AC-13, BR-01, BR-02, BR-03, BR-04, BR-07, LIB-4000, LIB-4001, LIB-4002, LIB-4003, LIB-4004, LIB-4005, LIB-4006, LIB-4007, LIB-4008, LIB-4009, LIB-40010, LIB-40011, LIB-40012, LIB-4041, LIB-4091, LIB-5001, LIB-5031
**Source:** UI § 4 Screen 3, § 5–7 · requirements § 4 AC-01 to AC-05, AC-11, AC-12, AC-13
**Files:** the Book form end-to-end tests

- [ ] **Write** — **Given** no books and every other detail valid, **when** the librarian saves the book (AC-02) → Book details with "The book was saved":

  | Field | Typed | Covers |
  |---|---|---|
  | Title | 200 characters | AC-02/Longest title |
  | Author | 200 characters | AC-02/Longest author |
  | ISBN | 978-0-306-40615-7 | AC-02/Valid 13-digit ISBN |
  | ISBN | 0-8044-2957-X | AC-02/Valid 10-character ISBN ending in X |
  | Category | History | AC-02/Listed category |
  | Number of copies | 0 | AC-02/Fewest copies |
  | Number of copies | 9,999 | AC-02/Most copies |

  **Refused** — each shows its code's message in the summary and under the field; everything typed is kept; no book is recorded.

  | Field | Typed | Code | Covers |
  |---|---|---|---|
  | Title | 201 characters | `LIB-4002` | AC-02/Title too long |
  | Title | empty | `LIB-4001` | AC-02/Title missing, BR-01 |
  | Title | 3 spaces | `LIB-4001` | AC-02/Title only spaces, BR-01 |
  | Author | 201 characters | `LIB-4004` | AC-02/Author too long |
  | Author | empty | `LIB-4003` | AC-02/Author missing, BR-01 |
  | Author | 3 spaces | `LIB-4003` | AC-02/Author only spaces, BR-01 |
  | ISBN | 978-0-306-40615-8 | `LIB-4006` | AC-02/Wrong check digit, BR-07 |
  | ISBN | 978030640615 | `LIB-4006` | AC-02/Wrong length, BR-07 |
  | ISBN | empty | `LIB-4005` | AC-02/ISBN missing, BR-01 |
  | Category | Sci-Fi can't be chosen; the API replies `LIB-4008` | `LIB-4008` | AC-02/Unlisted category, BR-04 |
  | Category | none chosen | `LIB-4007` | AC-02/Category missing, BR-01 |
  | Number of copies | 10,000 | `LIB-40010` | AC-02/Too many copies, BR-03 |
  | Number of copies | -1 | `LIB-40011` | AC-02/Negative copies, BR-03 |
  | Number of copies | 2.5 | `LIB-40012` | AC-02/Not a whole number, BR-03 |
  | Number of copies | empty | `LIB-4009` | AC-02/Copies missing, BR-01 |

  **Given** Books 1 and 2 (AC-04). A refusal shows `LIB-4091`'s message, and no book is added or changed.

  | Change | ISBN | Result | Covers |
  |---|---|---|---|
  | Add a book | 978-0-14-044913-6 | Saved | AC-04/New ISBN |
  | Add Physics Basics by Author 1 | 978-0-14-044913-6 | Saved | AC-04/Same title and author, new ISBN |
  | Add a book | 9780306406157 | Refused | AC-04/Same ISBN without hyphens, BR-02 |
  | Add a book | 978 0 306 40615 7 | Refused | AC-04/Same ISBN with spaces, BR-02 |
  | Add a book | 0-306-40615-2 | Refused | AC-04/10-character form of a recorded ISBN, BR-02 |
  | Update Book 2 | 978-0-306-40615-7 | Refused | AC-04/Another book's ISBN, BR-02 |
  | Update Book 1's title | 978-0-306-40615-7 | Saved | AC-04/Its own ISBN |

  Every other case:

  | Case | Given | When | Then | Covers |
  |---|---|---|---|---|
  | Add a book | No books | Saves Book 1's five details | "The book was saved"; Book 1 is in the list with those details | AC-01 |
  | Every problem together | No books | Saves an empty title, ISBN 978-0-306-40615-8 and -1 copies | The messages of `LIB-4001`, `LIB-4006` and `LIB-40011` together; not saved | AC-03 |
  | Update a book | Book 1 with 5 copies | Changes the copies to 0 and saves | "The book was saved"; Book 1 is in the list with 0 copies, other details unchanged | AC-05 |
  | Unavailable | API unreachable, no answer for 10 seconds, `LIB-5031`, `LIB-5001` | Saves a new book, then an update | "The book couldn't be saved. Try again."; everything typed is kept | AC-11/Saving |
  | Not recorded | Book 1 | Opens book 999 to update; saves an update the API answers with `LIB-4041` | `LIB-4041`'s message each time | AC-12 |
  | Unreadable request | API replies `LIB-4000` | Saves a book | "The book couldn't be saved. Try again."; everything typed is kept | AC-13 |
  | Keyboard and focus | No books | Saves a book with no title by keyboard only | Focus is on the summary; its link moves to Title | FR-06 |

- [ ] **Run** — all pass.

## 5 · Shoulder check (manual)

| AC / screen | Show | Expect | ✓ |
|---|---|---|---|
| AC-01 Add a book | Add Book 1 with all five details | "The book was saved"; it is in the list | [ ] |
| AC-02 Check each detail | Save a book with a title of 201 characters | `LIB-4002`'s message; what was typed is kept | [ ] |
| AC-03 Every problem together | Save an empty title, ISBN 978-0-306-40615-8 and -1 copies | The messages of `LIB-4001`, `LIB-4006` and `LIB-40011` together | [ ] |
| AC-04 Duplicates | With Book 1 recorded, add a book with ISBN 0-306-40615-2 | `LIB-4091`'s message; not saved | [ ] |
| AC-05 Update a book | Change Book 1's copies from 5 to 0 | "The book was saved"; 0 copies in the list | [ ] |
| AC-06 Pages | With 45 books, open pages 1 and 3 | Title 01 to 20, then Title 41 to 45; "45 books" | [ ] |
| AC-07 No books | Open the list with no books recorded | "No books are recorded yet" | [ ] |
| AC-08 Search | Search physics in History; then chemistry in any category | Book 3 only; then "No books match your search" | [ ] |
| AC-09 Review a book | Open Book 1 from the list | Its five details, **Update book**, no way to delete it | [ ] |
| AC-10 Many books | With 10,000 books, open the list, then search with a category | Each shows within 2 seconds | [ ] |
| AC-11 Unavailable | Stop the API; search, then save a book | Told to try again each time; what was typed is kept | [ ] |
| AC-12 Not recorded | Open the address of book 999 | `LIB-4041`'s message | [ ] |
| AC-13 Unreadable request | Have the API reply `LIB-4000` to a save | "The book couldn't be saved. Try again."; nothing saved | [ ] |
| Book list — states | Loading · nothing recorded · no match · unavailable | as UI § 5 | [ ] |
| Book details — states | Loading · saved · not recorded · unavailable | as UI § 5 | [ ] |
| Book form — states | Loading · saving · refused · not recorded · unavailable | as UI § 5 | [ ] |

**Checked by:** — · **With developer:** — · **Date:** —

## Coverage

| Requirement | Built by | Unit tested by | End-to-end | Shoulder check |
|---|---|---|---|---|
| FR-01 Add a book | F01, F02, F07, F09, F10 | F01, F02, F07, F09, F10 | E04 | — |
| FR-02 Update a book | F01, F02, F07, F09, F10 | F01, F02, F07, F09, F10 | E04 | — |
| FR-03 List every book | F01, F02, F03, F05, F06, F09, F10 | F01, F02, F03, F05, F06, F09, F10 | E02 | — |
| FR-04 Search and narrow | F01, F03, F06, F09, F10 | F01, F03, F06, F09, F10 | E02 | — |
| FR-05 Review a book | F01, F02, F04, F09, F10 | F01, F02, F04, F09, F10 | E03 | — |
| FR-06 Refuse and explain | F01, F08, F10 | F01, F08, F10 | E04 | — |
| AC-01 Add a book | F07 | F07 | E04 | ✓ |
| AC-02 Check each detail | F08 | F08 | E04 | ✓ |
| AC-03 Name every problem together | F08 | F08 | E04 | ✓ |
| AC-04 Prevent duplicates | F08 | F08 | E04 | ✓ |
| AC-05 Update a book | F07 | F07 | E04 | ✓ |
| AC-06 List books in pages | F03, F05 | F03, F05 | E02 | ✓ |
| AC-07 No books recorded | F06 | F06 | E02 | ✓ |
| AC-08 Search and narrow the list | F03, F06 | F03, F06 | E02 | ✓ |
| AC-09 Review a book | F04 | F04 | E03 | ✓ |
| AC-10 Quick results with many books | F03, F05 | F03, F05 | E02 | ✓ |
| AC-11 System unavailable | F01, F04, F06, F07, F08 | F01, F04, F06, F07, F08 | E02, E03, E04 | ✓ |
| AC-12 Book not recorded | F04, F07, F08 | F04, F07, F08 | E03, E04 | ✓ |
| AC-13 Request that can't be read | F06, F08 | F06, F08 | E02, E04 | ✓ |
| BR-01 All five details mandatory | F08 | F08 | E04 | — |
| BR-02 No duplicate ISBN | F08 | F08 | E04 | — |
| BR-03 Copies 0 to 9,999 | F07, F08 | F07, F08 | E04 | — |
| BR-04 One of nine categories | F07, F08 | F07, F08 | E04 | — |
| BR-05 Never deleted | F04 | F04 | E03 | — |
| BR-06 Local or test use only | F02 | F02 | — | — |
| BR-07 Valid ISBN | F08 | F08 | E04 | — |
| `LIB-4000` | F06, F08 | F06, F08 | E02, E04 | — |
| `LIB-4001` | F08 | F08 | E04 | — |
| `LIB-4002` | F08 | F08 | E04 | — |
| `LIB-4003` | F08 | F08 | E04 | — |
| `LIB-4004` | F08 | F08 | E04 | — |
| `LIB-4005` | F08 | F08 | E04 | — |
| `LIB-4006` | F08 | F08 | E04 | — |
| `LIB-4007` | F08 | F08 | E04 | — |
| `LIB-4008` | F08 | F08 | E04 | — |
| `LIB-4009` | F08 | F08 | E04 | — |
| `LIB-40010` | F08 | F08 | E04 | — |
| `LIB-40011` | F08 | F08 | E04 | — |
| `LIB-40012` | F08 | F08 | E04 | — |
| `LIB-4041` | F04, F07, F08 | F04, F07, F08 | E03, E04 | — |
| `LIB-4091` | F08 | F08 | E04 | — |
| `LIB-5001` | F04, F06, F07, F08 | F04, F06, F07, F08 | E02, E03, E04 | — |
| `LIB-5031` | F04, F06, F07, F08 | F04, F06, F07, F08 | E02, E03, E04 | — |

Checked by unit test only: F02's `127.0.0.1` address (BR-06) — because end-to-end tests run on the same computer.

All requirements built and proved ✓

## Change log

| Date | Change | By |
|---|---|---|
| 2026-12-22 | v1 — initial tasks, approved | @ArunVijay-VS |
