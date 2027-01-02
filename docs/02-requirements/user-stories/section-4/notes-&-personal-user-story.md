
# 4.5 Notes & Personal Information

## 4.5.1 Overview

The Notes & Personal Information module allows registered users to create and manage personal notes, organize notes using categories, search existing notes, and store important personal information for future reference.

The module contains two main feature areas:

1. **Notes Management:** Create, view, edit, delete, categorize, and search personal notes.
2. **Personal Information Management:** Store, view, edit, and delete important personal information.

The module is intended to provide users with a centralized place to maintain useful information they may need in their daily personal lives.

### Feature Groups

1. Notes Management
2. Personal Information Management
3. Access and Data Protection

---

## 4.5.2 Notes Management

### US-NOT-001: Create a Personal Note

| Field | Details |
|---|---|
| User Story ID | US-NOT-001 |
| Title | Create a Personal Note |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-001 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Authenticated user |

**User Story**

As a registered user,  
I want to create personal notes with a title and content,  
So that I can record and preserve important information for future reference.

**Acceptance Criteria**

```gherkin id="not001"
Scenario: Successfully create a personal note
Given the user is authenticated
And the user is on the note creation interface
When the user enters a valid title and note content
And saves the note
Then the system shall create the personal note
And display the saved note

Scenario: Create a note with missing required information
Given the user is creating a personal note
When the user submits the note without a required title or content
Then the system shall prevent saving
And display appropriate validation messages

Scenario: Cancel note creation
Given the user is entering new note information
When the user cancels without saving
Then the system shall not create the note
```

### US-NOT-002: View Personal Notes

| Field | Details |
|---|---|
| User Story ID | US-NOT-002 |
| Title | View Personal Notes |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-002 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-NOT-001 |

**User Story**

As a registered user,  
I want to view my saved personal notes,  
So that I can access information I have previously recorded.

**Acceptance Criteria**

```gherkin id="not002"
Scenario: View saved personal notes
Given the user has created personal notes
When the user opens the notes section
Then the system shall display the user's saved notes

Scenario: Open an individual note
Given the user has saved personal notes
When the user selects a note
Then the system shall display the selected note's title and content

Scenario: No personal notes are available
Given the user has not created any personal notes
When the user opens the notes section
Then the system shall display an appropriate empty state

Scenario: Access another user's notes
Given the user is authenticated
When the user attempts to access another user's note
Then the system shall deny access
And shall not expose the other user's note information
```

### US-NOT-003: Edit Personal Notes

| Field | Details |
|---|---|
| User Story ID | US-NOT-003 |
| Title | Edit Personal Notes |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-003 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-NOT-001 |

**User Story**

As a registered user,  
I want to edit my existing personal notes,  
So that I can correct or update the information I have recorded.

**Acceptance Criteria**

```gherkin id="not003"
Scenario: Successfully edit a personal note
Given the user has an existing personal note
When the user updates its title or content
And saves the changes
Then the system shall save the updated information
And display the updated note

Scenario: Submit invalid note information
Given the user is editing a personal note
When the user submits the note with missing required information
Then the system shall reject the changes
And display appropriate validation messages

Scenario: Cancel note editing
Given the user has modified an existing personal note
When the user cancels without saving
Then the system shall preserve the previously saved note information
```

### US-NOT-004: Delete Personal Notes

| Field | Details |
|---|---|
| User Story ID | US-NOT-004 |
| Title | Delete Personal Notes |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-004 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-NOT-001 |

**User Story**

As a registered user,  
I want to delete personal notes that I no longer need,  
So that I can keep my notes organized and remove unwanted information.

**Acceptance Criteria**

```gherkin id="not004"
Scenario: Successfully delete a personal note
Given the user has an existing personal note
When the user selects the delete option
And confirms the deletion if confirmation is requested
Then the system shall delete the selected note
And remove it from the notes section

Scenario: Cancel note deletion
Given the user has selected a note for deletion
When the user cancels the deletion
Then the system shall retain the selected note

Scenario: View notes after deletion
Given a personal note has been successfully deleted
When the user views the notes section
Then the system shall not display the deleted note
```

### US-NOT-005: Maintain Note Creation and Last-Updated Timestamps

| Field | Details |
|---|---|
| User Story ID | US-NOT-005 |
| Title | Maintain Note Creation and Last-Updated Timestamps |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-005, NOT-FR-006 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-NOT-001, US-NOT-003 |

**User Story**

As a registered user,  
I want the system to maintain creation and last-updated dates and times for my notes,  
So that I can understand when a note was created and most recently modified.

**Acceptance Criteria**

```gherkin id="not005"
Scenario: Record note creation date and time
Given the user is creating a new personal note
When the user successfully saves the note
Then the system shall automatically record its creation date and time

Scenario: Record note last-updated date and time
Given the user has an existing personal note
When the user successfully updates the note
Then the system shall update its last-updated date and time

Scenario: Preserve creation timestamp after editing
Given the user has an existing personal note
When the user edits and saves the note
Then the system shall preserve its original creation date and time
And update only the last-updated date and time

Scenario: View note timestamps
Given the user has a saved personal note
When the user views the note
Then the system shall display its creation and last-updated date and time
```

### US-NOT-006: Organize Notes Using Categories

| Field | Details |
|---|---|
| User Story ID | US-NOT-006 |
| Title | Organize Notes Using Categories |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-007, NOT-FR-008 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-NOT-001, US-NOT-002 |

**User Story**

As a registered user,  
I want to organize my personal notes using predefined and custom categories,  
So that I can group related notes and find them more easily.

**Acceptance Criteria**

```gherkin id="not006"
Scenario: View available predefined categories
Given the user is creating or organizing a personal note
When the user opens the category selection interface
Then the system shall display the available predefined categories

Scenario: Create a custom category
Given the user is managing note categories
When the user enters a valid custom category name
And saves the category
Then the system shall create the custom category
And make it available for organizing notes

Scenario: Assign a category to a note
Given the user has an existing personal note
And available categories exist
When the user selects a category for the note
And saves the changes
Then the system shall associate the selected category with the note

Scenario: View notes by category
Given the user has notes assigned to different categories
When the user selects a category
Then the system shall display the notes associated with that category

Scenario: View a category without assigned notes
Given a category has no associated notes
When the user selects that category
Then the system shall display an appropriate empty state
```

### US-NOT-007: Search Notes by Title or Content

| Field | Details |
|---|---|
| User Story ID | US-NOT-007 |
| Title | Search Notes by Title or Content |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-011 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-NOT-001, US-NOT-002 |

**User Story**

As a registered user,  
I want to search my personal notes using their titles or content,  
So that I can quickly find specific information without manually browsing all my notes.

**Acceptance Criteria**

```gherkin id="not007"
Scenario: Search notes using a title keyword
Given the user has saved personal notes
When the user searches using a keyword present in a note title
Then the system shall display matching notes

Scenario: Search notes using a content keyword
Given the user has saved personal notes
When the user searches using a keyword present in note content
Then the system shall display matching notes

Scenario: Search using a keyword matching multiple notes
Given multiple notes contain the searched keyword
When the user performs the search
Then the system shall display all matching notes

Scenario: Search without matching results
Given the user has saved personal notes
When the user searches using a keyword that matches no notes
Then the system shall display an appropriate no-results message

Scenario: Search with an empty query
Given the user is on the notes search interface
When the user submits an empty search query
Then the system shall handle the request appropriately
And shall not produce an invalid search operation
```

---

## 4.5.3 Personal Information Management

### US-NOT-008: Store General Personal Information

| Field | Details |
|---|---|
| User Story ID | US-NOT-008 |
| Title | Store General Personal Information |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-009 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Authenticated user |

**User Story**

As a registered user,  
I want to store general personal information such as contact details, important dates, and document reference information,  
So that I can maintain important personal information in one place.

**Acceptance Criteria**

```gherkin id="not008"
Scenario: Successfully store personal information
Given the user is authenticated
And the user is on the personal information interface
When the user enters valid personal information
And saves the information
Then the system shall store the personal information
And make it available for future viewing

Scenario: Store different types of personal information
Given the user is adding personal information
When the user enters supported information such as contact details, important dates, or document reference information
And saves the information
Then the system shall store the entered information

Scenario: Submit incomplete or invalid personal information
Given the user is entering personal information
When the user submits invalid or incomplete required information
Then the system shall prevent saving
And display appropriate validation messages

Scenario: Store document reference information
Given the user wants to record information about an important document
When the user enters the relevant document reference information
And saves the information
Then the system shall store the document reference information
And shall not require an actual document upload
```

### US-NOT-009: View Stored Personal Information

| Field | Details |
|---|---|
| User Story ID | US-NOT-009 |
| Title | View Stored Personal Information |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-010 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-NOT-008 |

**User Story**

As a registered user,  
I want to view my stored personal information,  
So that I can access important details whenever I need them.

**Acceptance Criteria**

```gherkin id="not009"
Scenario: View stored personal information
Given the user has stored personal information
When the user opens the personal information section
Then the system shall display the user's stored information

Scenario: View a specific personal information record
Given the user has multiple personal information records
When the user selects a particular record
Then the system shall display the selected record's information

Scenario: No personal information is available
Given the user has not stored any personal information
When the user opens the personal information section
Then the system shall display an appropriate empty state

Scenario: Access another user's personal information
Given the user is authenticated
When the user attempts to access another user's personal information
Then the system shall deny access
And shall not expose the other user's information
```

### US-NOT-010: Edit Stored Personal Information

| Field | Details |
|---|---|
| User Story ID | US-NOT-010 |
| Title | Edit Stored Personal Information |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-010 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-NOT-008 |

**User Story**

As a registered user,  
I want to edit my stored personal information,  
So that I can keep my information accurate and up to date.

**Acceptance Criteria**

```gherkin id="not010"
Scenario: Successfully edit personal information
Given the user has an existing personal information record
When the user updates its information
And saves the changes
Then the system shall save the updated information
And display the updated record

Scenario: Submit invalid personal information
Given the user is editing a personal information record
When the user submits invalid information
Then the system shall reject the changes
And display appropriate validation messages

Scenario: Cancel personal information editing
Given the user has modified a personal information record
When the user cancels without saving
Then the system shall preserve the previously saved information
```

### US-NOT-011: Delete Stored Personal Information

| Field | Details |
|---|---|
| User Story ID | US-NOT-011 |
| Title | Delete Stored Personal Information |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-010 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-NOT-008 |

**User Story**

As a registered user,  
I want to delete personal information that I no longer need,  
So that I can remove outdated or unwanted information.

**Acceptance Criteria**

```gherkin id="not011"
Scenario: Successfully delete personal information
Given the user has an existing personal information record
When the user selects the delete option
And confirms the deletion if confirmation is requested
Then the system shall delete the selected record
And remove it from the personal information section

Scenario: Cancel personal information deletion
Given the user has selected a personal information record for deletion
When the user cancels the deletion
Then the system shall retain the selected record

Scenario: View personal information after deletion
Given a personal information record has been successfully deleted
When the user views the personal information section
Then the system shall not display the deleted record
```

---

## 4.5.4 Access and Data Protection

### US-NOT-012: Access Notes and Personal Information Securely

| Field | Details |
|---|---|
| User Story ID | US-NOT-012 |
| Title | Access Notes and Personal Information Securely |
| Module | Notes & Personal Information |
| Related Requirements | NOT-FR-012 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Authenticated user |

**User Story**

As a registered user,  
I want my notes and personal information to be accessible only through authorized access,  
So that my private information remains protected.

**Acceptance Criteria**

```gherkin id="not012"
Scenario: Access notes as an authenticated user
Given the user is authenticated
When the user opens the notes section
Then the system shall allow access to the user's own notes

Scenario: Access personal information as an authenticated user
Given the user is authenticated
When the user opens the personal information section
Then the system shall allow access to the user's own personal information

Scenario: Attempt to access protected information without authentication
Given the user is not authenticated
When the user attempts to access notes or personal information
Then the system shall deny access
And require authentication

Scenario: Attempt to access another user's records
Given the user is authenticated
When the user attempts to access another user's notes or personal information
Then the system shall deny access
And shall not expose the requested records
```

---

## 4.5.5 User Story Summary

| User Story ID | Title | Priority | Scope |
|---|---|---|---|
| US-NOT-001 | Create a Personal Note | Must Have | MVP |
| US-NOT-002 | View Personal Notes | Must Have | MVP |
| US-NOT-003 | Edit Personal Notes | Must Have | MVP |
| US-NOT-004 | Delete Personal Notes | Must Have | MVP |
| US-NOT-005 | Maintain Note Creation and Last-Updated Timestamps | Must Have | MVP |
| US-NOT-006 | Organize Notes Using Categories | Must Have | MVP |
| US-NOT-007 | Search Notes by Title or Content | Must Have | MVP |
| US-NOT-008 | Store General Personal Information | Must Have | MVP |
| US-NOT-009 | View Stored Personal Information | Must Have | MVP |
| US-NOT-010 | Edit Stored Personal Information | Must Have | MVP |
| US-NOT-011 | Delete Stored Personal Information | Must Have | MVP |
| US-NOT-012 | Access Notes and Personal Information Securely | Must Have | MVP |

**Total User Stories:** 12

**Priority Distribution:**
- Must Have: 12
- Should Have: 0
- Could Have: 0

**Scope Distribution:**
- MVP: 12
- Future: 0

---

## 4.5.6 Module-Level Notes

1. Notes and personal information must be maintained as separate record types.
2. Every personal note must contain a title and content.
3. Note creation date/time and last-updated date/time must be maintained automatically.
4. Notes must support predefined and user-created categories.
5. Users must be able to search notes using both title and content.
6. Personal information must support general information such as contact details, important dates, and document reference information.
7. Users must be able to create, view, edit, and delete their own personal information records.
8. All notes and personal information must be protected through authentication and authorization.
9. Users must not be able to access another user's records.
10. Document uploads and file storage are outside the MVP scope. The module stores document reference information only.
11. Shared profile attributes, such as height and sex, must use the shared profile source defined in the Health & Fitness and Cross-Module Integration requirements rather than maintaining duplicate values.
12. Changes to shared profile information must remain consistent across relevant modules and sections.

**End of Section 4.5 – Notes & Personal Information**
