# Manage Book Records – UI Design Specification

| Field | Details |
|---|---|
| **Project** | AXW – axworks3 |
| **Feature** | Manage Book Records (AXW-C001-U001) |
| **Epic / Ticket** | [#3 AXW-C001-U001 — manage-book-records](https://github.com/acxworkstemp/acxworks_artifacts_temp/issues/3) |
| **Target Repo** | ArunVijay-VS/lib_management_mcp_ui |
| **Target Branch** | AXW-C001-U001-ui |
| **Version** | v1.1.0 |
| **Status** | In Review |
| **UI/UX Designer** | – |
| **Product Owner** | – |
| **Technical Lead** | @ArunVijay-VS |
| **Last Updated** | 2026-12-22 |

---

## 1. Overview

These screens let the librarian find a book quickly, review its details, and add or update books. When a book can't be saved, the librarian sees everything that needs correcting at once.

**Requirements and goals:** [requirements.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/requirements.md)
**In scope:** Book list, Book details, Book form (add and update)
**Out of scope:** Deleting books (OUT-01), loans (OUT-02), maintaining the category list (OUT-03), sign-in (OUT-04)

No existing code in ArunVijay-VS/lib_management_mcp_ui (empty repo)

## 2. Design Reference

| Item | Details |
|---|---|
| **Screens** | [contracts/screens.html](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/contracts/screens.html) |
| **Design System / Version** | None: standard HTML controls |
| **API Documentation** | [api-design.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/api/api-design.md) |

---

## 3. User Flow

**Entry points:** The librarian opens `http://127.0.0.1:5173`, which shows the Book list
**Exit points:** Book details after a save, or the Book list through **Back to book list**

```mermaid
flowchart TD
    Entry(["Librarian opens the system"]) --> BookList["Book list"]
    BookList -->|"Search or change page (AC-06, AC-08)"| BookList
    BookList -->|"Open a book (AC-09)"| BookDetails["Book details"]
    BookList -->|"Add book (AC-01)"| BookForm["Book form"]
    BookDetails -->|"Update book (AC-05)"| BookForm
    BookForm -->|"Save, accepted (AC-01, AC-05)"| BookSaved["Book details with confirmation"]
    BookForm -.->|"Save, refused (AC-02, AC-03, AC-04)"| BookFormProblems["Book form with problems"]
    BookFormProblems -->|"Correct and save"| BookSaved
    BookForm -.->|"Save, unavailable (AC-11)"| BookFormUnavailable["Book form with try again message"]
    BookFormUnavailable -->|"Save again"| BookSaved
    BookList -.->|"Loading fails (AC-11)"| BookListUnavailable["Book list with try again message"]
    BookListUnavailable -->|"Try again"| BookList
    BookDetails -.->|"Loading fails (AC-11)"| BookDetailsUnavailable["Book details with try again message"]
    BookDetailsUnavailable -->|"Try again"| BookDetails
    BookForm -->|"Back to book list"| BookList
    BookDetails -->|"Back to book list"| BookList
    BookDetails -.->|"Not recorded (AC-12)"| BookNotRecorded["Book is not recorded message"]
    BookForm -.->|"Not recorded (AC-12)"| BookNotRecorded
    BookNotRecorded -->|"Back to book list"| BookList
    BookSaved --> Exit(["Book saved"])
```

---

## 4. Screen Specifications

### Screen 1 – Book list

Address: `/books`. The search text, category and page number are kept in the address, so going back or reloading shows the same results.

| Attribute | Details |
|---|---|
| **Purpose** | New. Find a book among every recorded book (FR-03, FR-04) |
| **Entry Points** | Opening the system; **Back to book list** on the other screens |
| **Primary Action** | Search for a book and open it |
| **Mock-up** | [contracts/screens.html](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/contracts/screens.html) — Book list |
| **Linked Requirements** | FR-03, FR-04; AC-06, AC-07, AC-08, AC-10, AC-11 |

#### Content and Components

| Element | Component | Data Source / Field | Behavior / Notes |
|---|---|---|---|
| Page heading | Heading 1 | – | "Books" |
| **Add book** | Link | – | Opens the Book form (FR-01) |
| Search text | Text field | `GET /books` → `searchText` | Label "Search by title, author or ISBN" |
| Category | Drop-down list | `GET /books` → `category` | "Any category", then the nine categories in the order of BR-04 |
| **Search** | Button | – | Applies the search text and category together |
| Total | Text | `totalMatchingBooks` | "45 books", or "1 book" (AC-06, AC-08) |
| Books | Table | `books[]` | Columns Title, Author, ISBN, Category, Copies, in the order the API returns them (AC-06) |
| Title in each row | Link | `books[].title`, `books[].bookId` | Opens Book details |
| Copies in each row | Text, right-aligned | `books[].numberOfCopies` | 0 is shown as 0 (DEC-03) |
| Pages | Navigation with **Previous**, page numbers and **Next** | `pageNumber`, `totalPages` | Hidden when there is one page or none. The current page is marked. With more than 7 pages: first, last, current and its neighbours |

#### User Actions

| Action | Trigger | Result | API Call |
|---|---|---|---|
| Open the list | Opening the system | Page 1 of every book, in title order, with the total (AC-06) | `GET /books?pageNumber=1` |
| Search | **Search**, or Enter in the search text | Matching books from page 1, with the total (AC-08) | `GET /books?searchText=<text>&category=<category>&pageNumber=1` |
| Change page | A page number, **Previous** or **Next** | That page of the same search (AC-06) | `GET /books?searchText=<text>&category=<category>&pageNumber=<page>` |
| Open a book | A title | Book details (AC-09) | `GET /books/{bookId}` |
| Try again | **Try again** after loading fails | Repeats the same request (AC-11) | `GET /books` |

#### Pagination, Filters and Sorting

| Control | Options | Default | Notes |
|---|---|---|---|
| Page size | 20 | 20 | Fixed (Q-04) |
| Search text | Any text | Empty | Kept when the page changes and when loading fails (AC-11) |
| Category | Any category, or one of the nine | Any category | Kept when the page changes and when loading fails |
| Sorting | Title A–Z | Title A–Z | Fixed (Q-04) |

### Screen 2 – Book details

Address: `/books/{bookId}`

| Attribute | Details |
|---|---|
| **Purpose** | New. Review one book (FR-05) |
| **Entry Points** | A title in the Book list; a successful save |
| **Primary Action** | Review the book and go on to update it |
| **Mock-up** | [contracts/screens.html](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/contracts/screens.html) — Book details |
| **Linked Requirements** | FR-05, FR-01, FR-02; AC-01, AC-05, AC-09, AC-11, AC-12 |

#### Content and Components

| Element | Component | Data Source / Field | Behavior / Notes |
|---|---|---|---|
| Confirmation | Message | – | "The book was saved", only straight after a save (AC-01, AC-05). Gone after leaving or reloading the screen |
| Page heading | Heading 1 | `title` | – |
| Details | Description list | `title`, `author`, `isbn`, `category`, `numberOfCopies` | Labels Title, Author, ISBN, Category, Number of copies (AC-09) |
| **Update book** | Link | `bookId` | Opens the Book form with these details (AC-09) |
| **Back to book list** | Link | – | Returns to the last search and page |

There is no delete control (BR-05, AC-09).

#### User Actions

| Action | Trigger | Result | API Call |
|---|---|---|---|
| Review a book | Opening the screen | All five details are shown (AC-09) | `GET /books/{bookId}` |
| Update the book | **Update book** | Book form with the recorded details | `GET /books/{bookId}` |
| Try again | **Try again** after loading fails | Repeats the same request (AC-11) | `GET /books/{bookId}` |

### Screen 3 – Book form

Addresses: `/books/new` to add, `/books/{bookId}/edit` to update

| Attribute | Details |
|---|---|
| **Purpose** | New. Add a book or update its details (FR-01, FR-02, FR-06) |
| **Entry Points** | **Add book** in the Book list; **Update book** in Book details |
| **Primary Action** | Save the book |
| **Mock-up** | [contracts/screens.html](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/main/AXW/C001/U001/contracts/screens.html) — Book form |
| **Linked Requirements** | FR-01, FR-02, FR-06; AC-01, AC-02, AC-03, AC-04, AC-05, AC-11, AC-12 |

#### Content and Components

| Element | Component | Data Source / Field | Behavior / Notes |
|---|---|---|---|
| Page heading | Heading 1 | – | "Add book" or "Update book" |
| Problem summary | Message with a list of links | `problems[].message`, `problems[].fieldName` | After a refusal: "The book wasn't saved. Correct the following:", then every problem. Each link moves to its field (AC-03) |
| Title | Text field | `title` | Empty when adding, recorded title when updating |
| Author | Text field | `author` | As above |
| ISBN | Text field | `isbn` | As above. Hint "10 or 13 characters. Spaces and hyphens are allowed." |
| Category | Drop-down list | `category` | "Choose a category", then the nine categories in the order of BR-04 |
| Number of copies | Text field with a number keypad on phones | `numberOfCopies` | Hint "A whole number from 0 to 9,999" |
| Field problem | Text under the field | `problems[].message` | Shown beside the field it names, as well as in the summary |
| **Save** | Button | – | Always enabled, except while saving |
| **Back to book list** | Link | – | Leaves without saving |

#### User Actions

| Action | Trigger | Result | API Call |
|---|---|---|---|
| Open a book to update | Opening the screen from **Update book** | The form holds the recorded details | `GET /books/{bookId}` |
| Add a book | **Save** when adding | Book details with "The book was saved" (AC-01), or every problem with what was typed kept (AC-02, AC-03, AC-04) | `POST /books` |
| Update a book | **Save** when updating | Book details with "The book was saved" (AC-05), or every problem with what was typed kept (AC-02, AC-03, AC-04) | `PUT /books/{bookId}` |

#### Fields and Validation

The API makes every check when the librarian saves; the screen doesn't check separately. This way a duplicate ISBN is named together with the other problems.

| Field | Type | Required | Validation Rule | Error Message |
|---|---|---|---|---|
| Title | text | Yes | 1–200 characters, without spaces around it (BR-01, Q-07) | "Title is required" / "Title can be at most 200 characters" |
| Author | text | Yes | 1–200 characters, without spaces around it (BR-01, Q-07) | "Author is required" / "Author can be at most 200 characters" |
| ISBN | text | Yes | 10 or 13 characters with a correct check digit, ignoring spaces and hyphens; a 10-character ISBN may end in X or x (BR-07); not on another book, in either form (BR-02, Q-05) | "ISBN is required" / "ISBN is not valid" / "A book with this ISBN is already recorded" |
| Category | select | Yes | One of the nine categories (BR-04) | "Category is required" / "Category must be one from the list" |
| Number of copies | number | Yes | Whole number, 0–9999 (BR-03, Q-07) | "Number of copies is required" / "Copies must be a whole number" / "Copies can't be negative" / "Copies can be at most 9,999" |

- The title and author fields don't cut off long text, so the librarian sees the message instead of losing characters.
- Number of copies can be typed with or without a thousands comma: 9999 or 9,999. Anything that isn't a number is sent as typed and refused by the API as not a whole number.
- An empty field is sent as empty text; an empty Number of copies is sent as null.

---

## 5. UI States and Behavior

| State | Trigger | What the User Sees | Applies to Screen(s) |
|---|---|---|---|
| **Loading** | Books or a book are being loaded | "Loading books…" or "Loading book…". In the Book list, the earlier results stay visible but dimmed until the new ones arrive | Book list, Book details, Book form (update) |
| **Empty, nothing recorded** | No search text, any category, `totalMatchingBooks` is 0 | "No books are recorded yet" (AC-07), with **Add book** available | Book list |
| **Empty, no match** | A search text or category is set and `totalMatchingBooks` is 0 | "No books match your search" (AC-08); the search text and category stay | Book list |
| **Submitting** | **Save** is pressed | **Save** reads "Saving…" and can't be pressed again; the fields can't be changed | Book form |
| **Refused** | LIB-4001 to LIB-4009, LIB-40010 to LIB-40012, LIB-4091 | The problem summary and a message at each field; everything typed is kept (AC-02, AC-03, AC-04) | Book form |
| **Error, loading** | LIB-5001, LIB-5031, no connection, or no answer within 10 seconds | "Books couldn't be loaded. Try again." with **Try again**; the search text and category stay (AC-11) | Book list, Book details, Book form (update) |
| **Error, saving** | LIB-5001, LIB-5031, no connection, or no answer within 10 seconds | "The book couldn't be saved. Try again."; everything typed is kept (AC-11) | Book form |
| **Error, not recorded** | LIB-4041 | "This book is not recorded" with **Back to book list** (AC-12) | Book details, Book form (update) |
| **Error, unreadable request** | LIB-4000 (AC-13); the screens never send such a request | Loading: "Books couldn't be loaded. Try again." Saving: "The book couldn't be saved. Try again." | All |
| **Success** | A save is accepted | Book details with "The book was saved" (AC-01, AC-05) | Book details |
| **Partial Data** | – | N/A – because each response holds everything the screen shows, or fails | All |
| **No Permission** | – | N/A – because there is no sign-in and no actor is refused (DEC-06) | All |
| **Offline / Timeout** | No connection, or no answer within 10 seconds | Same as **Error, loading** or **Error, saving** | All |

### Edge Cases

| Case | Expected Behavior |
|---|---|
| Title or author of 200 characters | Wraps onto more lines; never cut off (AC-02) |
| 10,000 books | One page of 20 at a time, shown within 2 seconds (AC-10) |
| Page number in the address after the last page | "No books on this page" with a link to page 1 |
| Category or page number in the address that isn't allowed | Ignored: any category, page 1 |
| Another librarian updates the same book first | The later save replaces the earlier one without a warning (D-003) |
| **Save** is pressed twice | Only one request is sent |
| The connection is lost after a new book was saved but before the reply | The librarian is told to try again; saving again is refused with "A book with this ISBN is already recorded" |
| Leaving the form without saving | What was typed is lost, without a warning |

---

## 6. Responsive Behavior

| Breakpoint | Width | Layout Changes |
|---|---|---|
| Mobile | < 600px | Book list: each book is a card with labelled details; search text, category and **Search** are stacked; pages show **Previous**, "Page 1 of 3" and **Next**. Book details and Book form: one column, **Save** at full width |
| Tablet | 600–1023px | Book list: table with all five columns, search controls on two lines. Book details and Book form: one column |
| Desktop | ≥ 1024px | Book list: table with all five columns, search controls on one line. Book details and Book form: one column, at most 640px wide |

Nothing scrolls sideways at a width of 320px or at 200% zoom.

---

## 7. Accessibility

Target standard: WCAG 2.2 AA

- [x] Color contrast meets the target ratio for text and controls: at least 4.5:1 for text and 3:1 for controls
- [x] All actions are reachable and usable by keyboard alone: standard links, buttons and fields; Enter searches or saves
- [x] Focus order is logical and the focus indicator is visible: it follows the reading order. Focus moves to the page heading on opening a screen, to the total or empty message after a search or page change, to the confirmation after a save, to the problem summary after a refusal, and to the error message after a failure
- [x] Interactive elements and status changes have screen-reader labels: every field has a visible label; each field problem is linked to its field; loading and saving are announced; page links read "Page 2"
- [x] Images and icons have alt text or are marked decorative: the screens use none
- [x] Status is never conveyed by color alone: every problem and confirmation is written in words
- [x] Touch targets meet the minimum size: at least 24 by 24 CSS pixels
- [x] Animations respect reduced-motion settings: the screens use none

## 8. API Dependencies

| Method | Endpoint | Used by Screen | Purpose | UI Handling on Failure |
|---|---|---|---|---|
| `GET` | `/books` | Book list | List and search books | LIB-4000, LIB-5001, LIB-5031 or no answer: "Books couldn't be loaded. Try again."; focus on the message |
| `GET` | `/books/{bookId}` | Book details, Book form (update) | Show a book, or fill the form | LIB-4041: "This book is not recorded"; focus on the message. LIB-5001, LIB-5031 or no answer: "Books couldn't be loaded. Try again."; focus on the message |
| `POST` | `/books` | Book form (add) | Add a book | LIB-4001 to LIB-4009, LIB-40010 to LIB-40012 and LIB-4091: the API's message for each, in the summary and at the field; focus on the summary. LIB-4000, LIB-5001, LIB-5031 or no answer: "The book couldn't be saved. Try again."; focus on the message |
| `PUT` | `/books/{bookId}` | Book form (update) | Update a book | As for `POST /books`. LIB-4041: "This book is not recorded"; focus on the message |

---

## 9. UI Test Automation

| Resource | Link |
|---|---|
| **Playwright Tests** | – |
| **Latest UI Test Run** | – |

---

## 10. Assumptions, Decisions and Open Questions

### Assumptions

None.

### Decisions

| ID | Decision | Rationale | Decided By | Date |
|---|---|---|---|---|
| D-001 | React with Vite, in TypeScript | The project's scaffolding standard has a layout for it | @ArunVijay-VS | 2026-12-22 |
| D-002 | English only, with all text kept in one place | The requirements only give English messages; other languages can be added later | @ArunVijay-VS | 2026-12-22 |
| D-003 | When two librarians save the same book, the later save replaces the earlier one without a warning | The requirements don't ask for a warning | @ArunVijay-VS | 2026-12-22 |
| D-004 | Runs only on the user's own computer, at `http://127.0.0.1:5173` | No sign-in yet (BR-06) | @ArunVijay-VS | 2026-12-22 |
| D-005 | Accessibility target WCAG 2.2 AA | The project standard's minimum | @ArunVijay-VS | 2026-12-22 |

### Open Questions

None.

---
