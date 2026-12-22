# Intent – Manage Book Records

| Field | Details |
| --- | --- |
| **Unit** | `AXW-C001-U001 – manage-book-records` |
| **Capability** | `AXW-C001` |
| **Lane** | `new-feature` |
| **Type** | `API + UI` |

## User Story

**As a** librarian, **I want** to add, update, view and search book records, **so that** I can quickly locate a book, review its information and update it when needed, while the library's records remain complete.

## Scope

| ID | In Scope |
| --- | --- |
| IN-01 | The librarian can add a book with its title, author, ISBN, category and number of copies. |
| IN-02 | The librarian can update the details of an existing book. |
| IN-03 | The librarian can see a list of every recorded book, with each book's title, author, ISBN, category and total number of copies. |
| IN-04 | The librarian can search or filter the book list by title, author, ISBN and category. |
| IN-05 | The librarian can open a book from the list to review its information. |
| IN-06 | When an incomplete, invalid or duplicate book is not saved, the librarian is told what needs to be corrected. |

| ID | Out of Scope |
| --- | --- |
| OUT-01 | Deleting book records. |
| OUT-02 | Loans, including showing how many copies are on loan. |
| OUT-03 | Maintaining the category list on screen. |
| OUT-04 | Sign-in. |

## Business Rules

| ID | Rule | Example |
| --- | --- | --- |
| BR-01 | Title, author, ISBN, category and number of copies are all mandatory when adding or updating a book. | A book with no author is not saved. |
| BR-02 | No two books can have the same ISBN. ISBNs are compared ignoring spaces and hyphens, when adding and when updating. | If `978-0-306-40615-7` is recorded, a book with `9780306406157` is not saved. |
| BR-03 | The number of copies must be a whole number and can't be negative; 0 is allowed. | 0 and 12 are accepted; -1 and 2.5 are not. |
| BR-04 | A book has one category from this list: Fiction, Non-Fiction, Science, Technology, History, Biography, Children, Reference, Other. | "History" is accepted; "Sci-Fi" is not. |
| BR-05 | Book records are never deleted. | A book with no copies left stays in the list with 0 copies. |
| BR-06 | The system is for local or test use only until sign-in is added. | It is not opened to live library use while it has no sign-in. |

## Dependencies

None.

## Decisions

| ID | Question | Decision | By | Date |
| --- | --- | --- | --- | --- |
| DEC-01 | What makes a book a duplicate? | Same ISBN, ignoring spaces and hyphens. Every book must have an ISBN. | `@ArunVijay-VS` | 2026-12-22 |
| DEC-02 | Which details are mandatory, and can the number of copies be 0? | All five are mandatory. Copies can be 0, must be a whole number and can't be negative. | `@ArunVijay-VS` | 2026-12-22 |
| DEC-03 | Which books does the list show? | Every recorded book, showing total copies. Loans are out of scope. | `@ArunVijay-VS` | 2026-12-22 |
| DEC-04 | Where do categories come from? | A fixed list that is part of the system: Fiction, Non-Fiction, Science, Technology, History, Biography, Children, Reference, Other. Maintaining it on screen is out of scope. | `@ArunVijay-VS` | 2026-12-22 |
| DEC-05 | Is this new, what does it include, and who is it for? | A new feature with an API and a UI, for librarians only. | `@ArunVijay-VS` | 2026-12-22 |
| DEC-06 | Is sign-in needed? | There is no sign-in yet. It is out of scope and not a dependency. The system is for local or test use only until sign-in is added. | `@ArunVijay-VS` | 2026-12-22 |
