# Manage Book Records – Requirements

| Field | Details |
|---|---|
| Unit ID | AXW-C001-U001 |
| Capability | AXW-C001 |
| Source Intent | AXW-C001-U001/intent.md (SoR artifact) |
| Status | success |

## 1. Story

**As a** librarian, **I want** to add, update, view and search book records, **so that** I can quickly locate a book, review its information and update it when needed, while the library's records remain complete.

## 2. Scope

**In:** adding a book; updating a book; listing every recorded book; searching the list and narrowing it by category; reviewing one book; refusing incomplete, invalid or duplicate books and saying what to correct.

**Out:** deleting book records; loans, including copies on loan; maintaining the category list on screen; sign-in.

## 3. Functional Requirements

| ID | Requirement | From |
|---|---|---|
| FR-01 | The system shall let the librarian add a book with its title, author, ISBN, category and number of copies. | IN-01, Q-08, Q-09 |
| FR-02 | The system shall let the librarian update the details of an existing book. | IN-02, BR-05, Q-08, Q-09 |
| FR-03 | The system shall list every recorded book with its details and total number of copies, in title order and in pages. | IN-03, DEC-03, Q-03, Q-04, Q-08 |
| FR-04 | The system shall let the librarian search the list by title, author or ISBN and narrow it by category. | IN-04, Q-02, Q-03, Q-06, Q-08, Q-09 |
| FR-05 | The system shall let the librarian open a book from the list to review its information. | IN-05, BR-05, Q-08, Q-09 |
| FR-06 | The system shall refuse to save an incomplete, invalid or duplicate book and tell the librarian everything that needs to be corrected. | IN-06, BR-01, BR-02, BR-03, BR-04, Q-01, Q-05, Q-07, Q-08 |

## 4. Acceptance Criteria

**Setup**
- The user is a librarian. There is no sign-in, and the system is in local or test use only (BR-06).
- Wherever an AC names these books, they are:

| Book | Title | Author | ISBN | Category | Copies |
|---|---|---|---|---|---|
| Book 1 | Physics Basics | Author 1 | 978-0-306-40615-7 | Science | 5 |
| Book 2 | World History | Author 2 | 0-8044-2957-X | History | 0 |
| Book 3 | History of Physics | Author 1 | 978-0-14-044913-6 | History | 3 |

**AC-01 – Add a book (FR-01)**
- Given Book 1 is not recorded
- When the librarian adds Book 1 with all five details
- Then the librarian is told the book was saved, and it appears in the list with those details

**AC-02 – Check each detail (FR-01, FR-02, FR-06)**
- Given the librarian is adding or updating a book, and every detail other than the one shown is valid
- When the librarian saves the book
- Then the outcome for each case below

| Case | Detail | Value | Outcome |
|---|---|---|---|
| Longest title | Title | 200 characters | Saved |
| Title too long | Title | 201 characters | Refused: title can be at most 200 characters |
| Title missing | Title | empty | Refused: title is required |
| Title only spaces | Title | 3 spaces | Refused: title is required |
| Longest author | Author | 200 characters | Saved |
| Author too long | Author | 201 characters | Refused: author can be at most 200 characters |
| Author missing | Author | empty | Refused: author is required |
| Author only spaces | Author | 3 spaces | Refused: author is required |
| Valid 13-digit ISBN | ISBN | 978-0-306-40615-7 | Saved |
| Valid 10-character ISBN ending in X | ISBN | 0-8044-2957-X | Saved |
| Wrong check digit | ISBN | 978-0-306-40615-8 | Refused: ISBN is not valid |
| Wrong length | ISBN | 978030640615 | Refused: ISBN is not valid |
| ISBN missing | ISBN | empty | Refused: ISBN is required |
| Listed category | Category | History | Saved |
| Unlisted category | Category | Sci-Fi | Refused: category must be one from the list |
| Category missing | Category | none chosen | Refused: category is required |
| Fewest copies | Copies | 0 | Saved |
| Most copies | Copies | 9,999 | Saved |
| Too many copies | Copies | 10,000 | Refused: copies can be at most 9,999 |
| Negative copies | Copies | -1 | Refused: copies can't be negative |
| Not a whole number | Copies | 2.5 | Refused: copies must be a whole number |
| Copies missing | Copies | empty | Refused: number of copies is required |

When refused, no book is added or changed, and what the librarian typed is kept.

**AC-03 – Name every problem together (FR-06)**
- Given the librarian has entered a book with an empty title, ISBN 978-0-306-40615-8 and -1 copies
- When the librarian saves the book
- Then it is not saved, and the title, ISBN and number of copies are all named together, each with what to correct

**AC-04 – Prevent duplicates (FR-01, FR-02, FR-06)**
- Given only Book 1 and Book 2 are recorded
- When the librarian saves the change shown, with all other details valid
- Then the outcome for each case below

| Case | Change | ISBN entered | Outcome |
|---|---|---|---|
| New ISBN | Add a book | 978-0-14-044913-6 | Saved |
| Same title and author, new ISBN | Add a book titled Physics Basics by Author 1 | 978-0-14-044913-6 | Saved |
| Same ISBN without hyphens | Add a book | 9780306406157 | Refused as a duplicate |
| Same ISBN with spaces | Add a book | 978 0 306 40615 7 | Refused as a duplicate |
| 10-character form of a recorded ISBN | Add a book | 0-306-40615-2 | Refused as a duplicate |
| Another book's ISBN | Update Book 2 | 978-0-306-40615-7 | Refused as a duplicate |
| Its own ISBN | Update Book 1's title | 978-0-306-40615-7 | Saved |

When refused, the librarian is told that a book with this ISBN is already recorded, and no book is added or changed.

**AC-05 – Update a book (FR-02)**
- Given Book 1 is recorded with 5 copies
- When the librarian changes its number of copies to 0 and saves
- Then the librarian is told the book was saved, and Book 1 stays in the list with 0 copies and its other details unchanged

**AC-06 – List books in pages (FR-03)**
- Given 45 books are recorded, titled Title 01 to Title 45, some with 0 copies
- When the librarian opens the page shown
- Then the outcome for each case below

| Case | Page | Outcome |
|---|---|---|
| First page | 1 | Title 01 to Title 20 |
| Last, part-filled page | 3 | Title 41 to Title 45 |

Every page shows the total of 45 books, and each book's title, author, ISBN, category and number of copies.

**AC-07 – No books recorded (FR-03)**
- Given no books are recorded
- When the librarian opens the book list
- Then the librarian is told that no books are recorded yet

**AC-08 – Search and narrow the list (FR-04)**
- Given only Book 1, Book 2 and Book 3 are recorded
- When the librarian searches with the text and category shown
- Then the outcome for each case below

| Case | Search text | Category | Outcome |
|---|---|---|---|
| Part of a title, different case | physics | any | Book 3, Book 1 |
| Author, different case | AUTHOR 2 | any | Book 2 |
| Part of an ISBN, typed without hyphens | 9780306 | any | Book 1 |
| Part of an ISBN, typed with spaces | 978 0 14 | any | Book 3 |
| Category only | empty | History | Book 3, Book 2 |
| Text and category | physics | History | Book 3 |
| Neither | empty | any | Book 3, Book 1, Book 2 |
| No match | chemistry | any | No books; the librarian is told that none match |

Results are in title order and show the total number of matching books.

**AC-09 – Review a book (FR-05)**
- Given Book 1 is recorded
- When the librarian opens Book 1 from the list
- Then its title, author, ISBN, category and number of copies are shown, and the librarian can update it but is given no way to delete it

**AC-10 – Quick results with many books (FR-03, FR-04)**
- Given 10,000 books are recorded
- When the librarian takes the action shown
- Then the outcome for each case below

| Case | Action | Outcome |
|---|---|---|
| List | Opens the book list | The first page is shown within 2 seconds |
| Search | Searches with a text and a category | The first page of matches is shown within 2 seconds |

**AC-11 – System unavailable (FR-01, FR-02, FR-03, FR-04, FR-05)**
- Given the system is unavailable
- When the librarian takes the action shown
- Then the outcome for each case below

| Case | Action | Outcome |
|---|---|---|
| Loading | Opens the list, searches, or opens a book | Told that books couldn't be loaded and to try again; any search typed is kept |
| Saving | Saves a new or updated book | Told that the book couldn't be saved and to try again; everything typed is kept |

**AC-12 – Book not recorded (FR-02, FR-05)**
- Given no book is recorded at the address used
- When the librarian opens or updates that book
- Then the librarian is told that this book is not recorded, and no book is added or changed

**AC-13 – Request that can't be read (FR-01, FR-02, FR-04)**
- Given a request that is malformed or holds something the system doesn't accept
- When the system receives it
- Then it is refused with a message that the request can't be read, and no book is added or changed

## Business Rules

| ID | Rule | Used In |
|---|---|---|
| BR-01 | Title, author, ISBN, category and number of copies are all mandatory. Spaces alone count as empty. | AC-02, AC-03 |
| BR-02 | No two books have the same ISBN. ISBNs are compared ignoring spaces and hyphens, and the 10- and 13-character ISBNs of one book are the same (Q-05). | AC-04 |
| BR-03 | The number of copies is a whole number from 0 to 9,999. | AC-02, AC-03, AC-05 |
| BR-04 | A book has one category from this list: Fiction, Non-Fiction, Science, Technology, History, Biography, Children, Reference, Other. | AC-02 |
| BR-05 | Book records are never deleted. | AC-05, AC-09 |
| BR-07 | An ISBN is valid when, ignoring spaces and hyphens, it has 10 or 13 characters and a correct check digit. A 10-character ISBN may end in X. | AC-02, AC-03 |

## Clarifications

| ID | Question | Decision and Reason | Affects | Status |
|---|---|---|---|---|
| Q-01 | What is a valid ISBN? | 10 or 13 characters with a correct check digit, to catch typing mistakes. | FR-06 / AC-02, AC-03 | Answered |
| Q-02 | How does searching work? | One search text matched against any part of the title, author or ISBN, ignoring case. Category narrows the results further. | FR-04 / AC-08 | Answered |
| Q-03 | What does "efficiently" mean? | With 10,000 books, the list and any search show results within 2 seconds. | FR-03, FR-04 / AC-10 | Answered |
| Q-04 | How is the list ordered and split? | By title A–Z, 20 a page, showing the total number of matching books. | FR-03 / AC-06, AC-08 | Answered |
| Q-05 | Are the 10- and 13-character ISBNs of one book duplicates? | Yes, because both identify the same book. | FR-06 / AC-04 | Answered |
| Q-06 | Does ISBN search ignore spaces and hyphens? | Yes, as in the duplicate check. | FR-04 / AC-08 | Answered |
| Q-07 | What limits apply? | Title and author up to 200 characters each; copies up to 9,999. Spaces alone count as empty. | FR-06 / AC-02 | Answered |
| Q-08 | What is the librarian told? | All problems at once; confirmation after saving; when nothing is recorded or matches; when the system is unavailable, with typed details kept. | FR-01 to FR-06 / AC-01, AC-02, AC-03, AC-05, AC-07, AC-08, AC-11 | Answered |
| Q-09 | What happens when a book isn't recorded, or a request can't be read? | The librarian is told the book is not recorded; an unreadable request is refused. Nothing is changed. Every error the system can return needs a criterion. | FR-01, FR-02, FR-04, FR-05 / AC-12, AC-13 | Answered |
