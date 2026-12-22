# Readiness – AXW-C001-U001 manage-book-records

**Ready with gaps**: 0 blocker · 0 major · 3 minor
Every requirement is designed and every error code has a criterion; three rules need tidying in the earlier documents.

| | |
|---|---|
| **Type** | API + UI |
| **API target repo** | ArunVijay-VS/lib_management_mcp_api @ AXW-C001-U001-api |
| **UI target repo** | ArunVijay-VS/lib_management_mcp_ui @ AXW-C001-U001-ui |
| **Date** | 2026-12-22 |
| **Checked by** | @ArunVijay-VS |
| **Status** | ready, unchanged · signal `warning` |
| **Model** | spec review: opus |
| **Documents** | [intent.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/571a01a0b5fa146ed12958ece2f2f256ad775048/AXW/C001/U001/intent.md) · [requirements.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/947614d97e496da572b653659e91a523f855e605/AXW/C001/U001/requirements.md) · [api-design.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/2f182804c816ab85a5eb6fe8c8bafcd46609552d/AXW/C001/U001/api/api-design.md) · [openapi.yaml](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/9b2e4b6b0754a8ff07f7929f0a7ab49f31ad07a4/AXW/C001/U001/contracts/openapi.yaml) · [ui-design.md](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/34a9b6da907ecef570b0713883daabd32e4e8513/AXW/C001/U001/ui/ui-design.md) · [screens.html](https://github.com/acxworkstemp/acxworks_artifacts_temp/blob/aadc8c927f679730aa8d1e9c22179d2e950ddac2/AXW/C001/U001/contracts/screens.html) |
| **Notes** | The mock-up was checked by reading its source, not in a browser. Mock-up cells are its state ids; a case with no state of its own names the nearest one. |

## Findings

| ID | Severity | Problem | Where | Fix by |
|---|---|---|---|---|
| F-01 | minor | BR-06 (local or test use only) is only in the Setup of requirements.md; it isn't in the Business Rules table and no AC cites it. | requirements.md §4 Setup and Business Rules | ba-unit-requirements |
| F-02 | minor | BR-02 and DEC-01 don't say that the 10- and 13-character ISBNs of one book are duplicates, which Q-05 settled later. | intent.md Business Rules and Decisions | ba-unit-intent |
| F-03 | minor | BR-03 and DEC-02 have no upper limit on copies, while Q-07 later settled 0 to 9,999. | intent.md Business Rules and Decisions | ba-unit-intent |

## Completeness

All required documents are present and filled in.

## Traceability

**Scope → FR** (from each FR's From cell)

| IN | Scope item | FR | Result |
|---|---|---|---|
| IN-01 | Add a book | FR-01 | ✓ |
| IN-02 | Update a book | FR-02 | ✓ |
| IN-03 | List every book | FR-03 | ✓ |
| IN-04 | Search or filter | FR-04 | ✓ |
| IN-05 | Open a book | FR-05 | ✓ |
| IN-06 | Told what to correct | FR-06 | ✓ |

**Functional requirements**

| FR | API | UI | Result |
|---|---|---|---|
| FR-01 | POST /books (§2) · BookResponse (§4) | Book form (§4) · Add book (§4) | ✓ |
| FR-02 | PUT /books/{bookId} (§2) · BookResponse (§4) | Book form (§4) | ✓ |
| FR-03 | GET /books (§2) · BookListResponse (§4) | Book list (§4) | ✓ |
| FR-04 | GET /books (§2) · searchText, category (§3) | Book list (§4) | ✓ |
| FR-05 | GET /books/{bookId} (§2) · BookResponse (§4) | Book details (§4) | ✓ |
| FR-06 | POST /books, PUT /books/{bookId} (§2) · ErrorResponse (§5) | Book form (§4) | ✓ |

**Acceptance criteria**

"–" in the Mock-up column means there is no preset state for that case. It is not a gap: the mock-up's simulated API applies the rule.

| AC | Case | API | UI | Mock-up | Result |
|---|---|---|---|---|---|
| AC-01 | – | POST /books 201 (§4) | Success (§5) | form-add · details-saved | ✓ |
| AC-02 | Longest title | title (§3) | Title (§4) · Edge Cases (§5) | details-long-title | ✓ |
| AC-02 | Title too long | LIB-4002 (§5) | Refused (§5) | form-limits | ✓ |
| AC-02 | Title missing | LIB-4001 (§5) | Refused (§5) | form-required | ✓ |
| AC-02 | Title only spaces | LIB-4001 (§5) | Refused (§5) | – | ✓ |
| AC-02 | Longest author | author (§3) | Author (§4) · Edge Cases (§5) | – | ✓ |
| AC-02 | Author too long | LIB-4004 (§5) | Refused (§5) | form-limits | ✓ |
| AC-02 | Author missing | LIB-4003 (§5) | Refused (§5) | form-required | ✓ |
| AC-02 | Author only spaces | LIB-4003 (§5) | Refused (§5) | – | ✓ |
| AC-02 | Valid 13-digit ISBN | isbn (§3) | ISBN (§4) | form-add | ✓ |
| AC-02 | Valid 10-character ISBN ending in X | isbn (§3) | ISBN (§4) | – | ✓ |
| AC-02 | Wrong check digit | LIB-4006 (§5) | Refused (§5) | form-refused | ✓ |
| AC-02 | Wrong length | LIB-4006 (§5) | Refused (§5) | – | ✓ |
| AC-02 | ISBN missing | LIB-4005 (§5) | Refused (§5) | form-required | ✓ |
| AC-02 | Listed category | category (§3) | Category (§4) | form-add | ✓ |
| AC-02 | Unlisted category | LIB-4008 (§5) | Refused (§5) | form-unlisted-category | ✓ |
| AC-02 | Category missing | LIB-4007 (§5) | Refused (§5) | form-required | ✓ |
| AC-02 | Fewest copies | numberOfCopies (§3) | Number of copies (§4) | – | ✓ |
| AC-02 | Most copies | numberOfCopies (§3) | Number of copies (§4) | – | ✓ |
| AC-02 | Too many copies | LIB-40010 (§5) | Refused (§5) | form-limits | ✓ |
| AC-02 | Negative copies | LIB-40011 (§5) | Refused (§5) | form-refused | ✓ |
| AC-02 | Not a whole number | LIB-40012 (§5) | Refused (§5) | form-not-whole | ✓ |
| AC-02 | Copies missing | LIB-4009 (§5) | Refused (§5) | form-required | ✓ |
| AC-03 | – | Checking rules (§3) · LIB-4001, LIB-4006, LIB-40011 (§5) | Problem summary (§4) · Refused (§5) | form-refused | ✓ |
| AC-04 | New ISBN | isbn (§3) | Success (§5) | form-add | ✓ |
| AC-04 | Same title and author, new ISBN | isbn (§3) | Success (§5) | – | ✓ |
| AC-04 | Same ISBN without hyphens | LIB-4091 (§5) | Refused (§5) | – | ✓ |
| AC-04 | Same ISBN with spaces | LIB-4091 (§5) | Refused (§5) | – | ✓ |
| AC-04 | 10-character form of a recorded ISBN | LIB-4091 (§5) | Refused (§5) | form-duplicate | ✓ |
| AC-04 | Another book's ISBN | LIB-4091 (§5) | Refused (§5) | – | ✓ |
| AC-04 | Its own ISBN | PUT duplicate check (§3) | Success (§5) | form-update | ✓ |
| AC-05 | – | PUT /books/{bookId} 200 (§4) | Success (§5) | form-update · details-saved | ✓ |
| AC-06 | First page | pageNumber (§3) · BookListResponse (§4) | Books, Total, Pages (§4) | list | ✓ |
| AC-06 | Last, part-filled page | pageNumber (§3) · BookListResponse (§4) | Books, Total, Pages (§4) | list-page-3 | ✓ |
| AC-07 | – | BookListResponse (§4) | Empty, nothing recorded (§5) | list-empty | ✓ |
| AC-08 | Part of a title, different case | searchText (§3) | Search (§4) | list-search | ✓ |
| AC-08 | Author, different case | searchText (§3) | Search (§4) | – | ✓ |
| AC-08 | Part of an ISBN, typed without hyphens | searchText (§3) | Search (§4) | – | ✓ |
| AC-08 | Part of an ISBN, typed with spaces | searchText (§3) | Search (§4) | – | ✓ |
| AC-08 | Category only | category (§3) | Category (§4) | – | ✓ |
| AC-08 | Text and category | searchText, category (§3) | Search (§4) | list-one-book | ✓ |
| AC-08 | Neither | searchText, category (§3) | Search (§4) | list | ✓ |
| AC-08 | No match | BookListResponse (§4) | Empty, no match (§5) | list-no-match | ✓ |
| AC-09 | – | GET /books/{bookId} 200 (§4) | Details, Update book (§4) | details | ✓ |
| AC-10 | List | Indexes (§6) · Service Levels (§7) | Edge Cases (§5) | list-10000 | ✓ |
| AC-10 | Search | Service Levels (§7) | Edge Cases (§5) | – | ✓ |
| AC-11 | Loading | LIB-5001, LIB-5031 (§5) | Error, loading (§5) | list-failed · details-failed · form-failed | ✓ |
| AC-11 | Saving | LIB-5001, LIB-5031 (§5) | Error, saving (§5) | form-save-failed | ✓ |
| AC-12 | – | LIB-4041 (§5) | Error, not recorded (§5) | details-not-recorded · form-not-recorded · form-save-not-recorded | ✓ |
| AC-13 | – | LIB-4000 (§5) | Error, unreadable request (§5) | – | ✓ |

**Business rules**

| BR | Rule | Enforced by | Result |
|---|---|---|---|
| BR-01 | Five details mandatory | API: BookRequest (§3), LIB-4001, LIB-4003, LIB-4005, LIB-4007, LIB-4009 (§5) · UI: Fields and Validation (§4) | ✓ |
| BR-02 | No duplicate ISBN | API: Duplicate check (§3), LIB-4091 (§5), isbnForComparison (§6) · UI: ISBN (§4) | ◐ F-02 |
| BR-03 | Copies whole, 0–9,999 | API: numberOfCopies (§3), LIB-40010 to LIB-40012 (§5) · UI: Number of copies (§4) | ◐ F-03 |
| BR-04 | One of nine categories | API: category (§3), LIB-4008 (§5) · UI: Category (§4) | ✓ |
| BR-05 | Never deleted | API: no delete operation (§2) · UI: no delete control (§4) | ✓ |
| BR-06 | Local or test use only | API: Exposure (§1), Authorization (§10) · UI: D-004 (§10) | ◐ F-01 |
| BR-07 | Valid ISBN | API: isbn (§3), LIB-4006 (§5) · UI: ISBN (§4) | ✓ |

**Error codes**

| Code | HTTP | Required by | In openapi.yaml | Log point (API §8) | UI state (named in UI §5; every code has a UI §8 failure row) | Result |
|---|---|---|---|---|---|---|
| LIB-4000 | 400 | AC-13 | ✓ | Request Validation | Error, unreadable request | ✓ |
| LIB-4001 | 400 | AC-02, AC-03, BR-01 | ✓ | Request Validation | Refused | ✓ |
| LIB-4002 | 400 | AC-02 | ✓ | Request Validation | Refused | ✓ |
| LIB-4003 | 400 | AC-02, BR-01 | ✓ | Request Validation | Refused | ✓ |
| LIB-4004 | 400 | AC-02 | ✓ | Request Validation | Refused | ✓ |
| LIB-4005 | 400 | AC-02, BR-01 | ✓ | Request Validation | Refused | ✓ |
| LIB-4006 | 400 | AC-02, AC-03, BR-07 | ✓ | Request Validation | Refused | ✓ |
| LIB-4007 | 400 | AC-02, BR-01 | ✓ | Request Validation | Refused | ✓ |
| LIB-4008 | 400 | AC-02, BR-04 | ✓ | Request Validation | Refused | ✓ |
| LIB-4009 | 400 | AC-02, BR-01 | ✓ | Request Validation | Refused | ✓ |
| LIB-40010 | 400 | AC-02, BR-03 | ✓ | Request Validation | Refused | ✓ |
| LIB-40011 | 400 | AC-02, AC-03, BR-03 | ✓ | Request Validation | Refused | ✓ |
| LIB-40012 | 400 | AC-02, BR-03 | ✓ | Request Validation | Refused | ✓ |
| LIB-4041 | 404 | AC-12 | ✓ | Business Logic – Refusals | Error, not recorded | ✓ |
| LIB-4091 | 409 (400 with other problems) | AC-04, BR-02 | ✓ | Business Logic – Refusals | Refused | ✓ |
| LIB-5001 | 500 | AC-11 | ✓ | Exception Handling | Error, loading · Error, saving | ✓ |
| LIB-5031 | 503 | AC-11 | ✓ | Database Operations | Error, loading · Error, saving | ✓ |

## Next step

Ready with gaps: run architect-unit-tasks.
