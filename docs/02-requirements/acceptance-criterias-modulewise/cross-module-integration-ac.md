# 3.10 Cross-Module Integration – Acceptance Criteria

## Overview

This section defines the acceptance criteria for the 12 Cross-Module Integration user stories.

The criteria cover:

- Linking existing tasks with goals and milestones.
- Navigating between linked tasks, goals, and milestones.
- Maintaining task and goal/milestone relationships.
- Linking tasks with scheduled activities.
- Navigating between linked tasks and scheduled activities.
- Maintaining task and scheduled activity relationships.
- Creating Money Management expenses from shopping purchases.
- Reviewing shopping purchase and expense relationships.
- Preventing duplicate expenses.
- Maintaining shared profile information across application sections.
- Maintaining valid relationships between modules.
- Preserving independent module functionality.

All 12 stories are classified as **Must Have** and included in the **MVP** release.

---

## 3.10.1 Task and Goal/Milestone Integration

### US-INT-001 – Link Existing Tasks to Goals or Milestones

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-001 | Given an existing task and an existing goal, when the user links the task to the goal, then the application must establish a relationship between those existing records. |
| AC-INT-002 | Given an existing task and an existing milestone, when the user links the task to the milestone, then the application must establish a relationship between those existing records. |
| AC-INT-003 | Given a task is linked to a goal or milestone, when the user reviews the linked records, then the application must identify the relationship correctly. |
| AC-INT-004 | Given a user attempts to link a task to an unavailable or nonexistent goal or milestone, when the application processes the request, then it must prevent the creation of an invalid relationship. |
| AC-INT-005 | Given the user links an existing task to a goal or milestone, when the relationship is saved, then the application must not create a duplicate task record. |

**Scope distinction:** US-GOL-020 owns the user-facing capability to link existing tasks to goals or milestones. This integration story focuses on establishing and maintaining the relationship correctly across modules.

### US-INT-002 – Navigate Between Linked Tasks, Goals, and Milestones

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-006 | Given a task is linked to a goal, when the user accesses the task's relationship information and selects the linked goal, then the application must navigate to the corresponding goal. |
| AC-INT-007 | Given a task is linked to a milestone, when the user accesses the task's relationship information and selects the linked milestone, then the application must navigate to the corresponding milestone or its relevant detail view. |
| AC-INT-008 | Given a goal or milestone contains linked tasks, when the user selects a linked task, then the application must navigate to the corresponding task or its relevant detail view. |
| AC-INT-009 | Given multiple tasks are linked to a goal or milestone, when the user reviews the relationships, then the application must navigate to the correct task selected by the user. |
| AC-INT-010 | Given a linked record is unavailable, when the user attempts to navigate to it, then the application must handle the unavailable destination without opening an unrelated record. |

### US-INT-003 – Maintain Task and Goal/Milestone Relationships

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-011 | Given a task is linked to a goal or milestone, when the user updates the task's information, then the application must preserve the relationship unless the relationship itself is intentionally changed. |
| AC-INT-012 | Given a task is linked to a goal or milestone, when the user deletes the relationship, then the application must remove the relationship without deleting the task, goal, or milestone. |
| AC-INT-013 | Given a task linked to a goal or milestone is deleted, when the deletion succeeds, then the application must remove the corresponding relationship while preserving the goal or milestone. |
| AC-INT-014 | Given a goal or milestone linked to a task is deleted, when the deletion succeeds, then the application must remove the corresponding relationship while preserving the task. |
| AC-INT-015 | Given a linked task's completion status changes, when the application updates the task, then the task's status must remain independently maintained and must not automatically change the linked goal or milestone status unless an explicitly approved rule requires it. |
| AC-INT-016 | Given a goal or milestone status changes, when the application saves the change, then it must not unintentionally modify the linked task's independent status. |
| AC-INT-017 | Given a relationship is removed or one linked record is deleted, when the remaining records are reviewed, then the application must not display a relationship that no longer exists. |

---

## 3.10.2 Task and Scheduled Activity Integration

### US-INT-004 – Link Task to Scheduled Activity

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-018 | Given an existing task and an existing scheduled activity, when the user links the task to the scheduled activity, then the application must establish a relationship between those existing records. |
| AC-INT-019 | Given a task is linked to a scheduled activity, when the user reviews the task or scheduled activity, then the application must identify the relationship correctly. |
| AC-INT-020 | Given a user attempts to link a task to an unavailable or nonexistent scheduled activity, when the application processes the request, then it must prevent the creation of an invalid relationship. |
| AC-INT-021 | Given the user links an existing task to a scheduled activity, when the relationship is saved, then the application must not create a duplicate task or scheduled activity. |

### US-INT-005 – Navigate Between Linked Tasks and Scheduled Activities

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-022 | Given a task is linked to a scheduled activity, when the user accesses the task's relationship information and selects the scheduled activity, then the application must navigate to the corresponding scheduled activity. |
| AC-INT-023 | Given a scheduled activity is linked to a task, when the user accesses its relationship information and selects the task, then the application must navigate to the corresponding task. |
| AC-INT-024 | Given multiple linked records exist, when the user selects a particular task or scheduled activity, then the application must navigate to the correct selected record. |
| AC-INT-025 | Given a linked task or scheduled activity is unavailable, when the user attempts to navigate to it, then the application must handle the unavailable destination without opening an unrelated record. |

### US-INT-006 – Maintain Task and Scheduled Activity Relationships

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-026 | Given a task is linked to a scheduled activity, when the user updates the task or scheduled activity, then the application must preserve the relationship unless it is intentionally changed. |
| AC-INT-027 | Given a task is linked to a scheduled activity, when the user removes the relationship, then the application must remove the relationship without deleting either record. |
| AC-INT-028 | Given a linked task is deleted, when the deletion succeeds, then the application must remove the corresponding relationship while preserving the scheduled activity. |
| AC-INT-029 | Given a linked scheduled activity is deleted, when the deletion succeeds, then the application must remove the corresponding relationship while preserving the task. |
| AC-INT-030 | Given the linked task's completion status changes, when the application saves the change, then the scheduled activity's independent status must remain unaffected unless an explicitly approved rule requires otherwise. |
| AC-INT-031 | Given the linked scheduled activity's status or timing changes, when the application saves the change, then the task's independent completion status must remain unaffected. |
| AC-INT-032 | Given a task and scheduled activity are linked, when either record is modified, then the application must maintain a valid relationship between the latest saved versions of the records. |

---

## 3.10.3 Shopping and Money Management Integration

### US-INT-007 – Create Money Expense from Shopping Purchase

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-033 | Given a shopping item has been marked as purchased, when the user chooses to create a Money Management expense, then the application must provide the defined expense-creation confirmation behavior. |
| AC-INT-034 | Given the user explicitly confirms expense creation, when the operation succeeds, then the application must create an expense in Money Management using the applicable shopping purchase information. |
| AC-INT-035 | Given the purchased shopping item has an actual price, when the expense is created, then the application must use the actual price rather than the estimated price. |
| AC-INT-036 | Given the user has not explicitly confirmed expense creation, when the shopping item is marked as purchased, then the application must not automatically create an expense. |
| AC-INT-037 | Given the user cancels expense creation, when the cancellation is processed, then the application must not create the expense and must preserve the shopping purchase record. |
| AC-INT-038 | Given the expense-creation operation fails, when the application handles the failure, then it must communicate the unsuccessful operation and must not present the expense as successfully created. |

### US-INT-008 – Review Shopping Purchase and Expense Relationships

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-039 | Given an expense has been created from a shopping purchase, when the user reviews the corresponding shopping item, then the application must identify its associated expense. |
| AC-INT-040 | Given a shopping purchase has an associated expense, when the user reviews the expense, then the application must provide a way to identify the originating shopping purchase. |
| AC-INT-041 | Given multiple shopping purchases have associated expenses, when the user reviews their relationships, then the application must associate each expense with the correct shopping purchase. |
| AC-INT-042 | Given a shopping purchase does not have an associated expense, when the user reviews its information, then the application must not display a nonexistent expense relationship. |
| AC-INT-043 | Given an associated expense is unavailable, when the user attempts to access it from the shopping purchase, then the application must handle the unavailable destination without opening an unrelated expense. |

### US-INT-009 – Prevent Duplicate Expenses

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-044 | Given a shopping purchase already has an associated expense, when the user attempts to create another expense from the same purchase, then the application must prevent an unintended duplicate expense. |
| AC-INT-045 | Given the user submits repeated expense-creation requests for the same shopping purchase, when the application processes those requests, then it must maintain only the valid intended expense relationship and prevent duplicate creation. |
| AC-INT-046 | Given an expense-creation request is already being processed, when another request for the same purchase is received, then the application must handle the requests without creating duplicate expenses. |
| AC-INT-047 | Given an expense-creation operation fails before an expense is successfully created, when the user retries the operation, then the application must allow a valid retry without incorrectly treating an unsuccessful attempt as a completed expense. |
| AC-INT-048 | Given a shopping purchase has a successfully created expense, when the application displays the purchase and expense relationship, then it must accurately identify the existing expense rather than presenting another expense as required. |

---

## 3.10.4 Shared Profile Information Integration

### US-INT-010 – Maintain Shared Profile Information Across Sections

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-049 | Given personal body profile information is maintained through its owning profile functionality, when another application section uses that information, then it must retrieve the shared profile data rather than maintain an independent conflicting copy. |
| AC-INT-050 | Given the user updates shared profile information, when the update is successfully saved, then the relevant application sections must reflect the updated information. |
| AC-INT-051 | Given the same shared profile information is displayed in multiple application sections, when the user accesses those sections after a successful update, then they must display consistent saved values. |
| AC-INT-052 | Given a shared profile update fails, when the application handles the failure, then it must not present the new information as successfully saved across application sections. |
| AC-INT-053 | Given the user accesses shared profile information from different application sections, when the information is retrieved, then the application must not unintentionally create separate conflicting profile records. |
| AC-INT-054 | Given a section uses shared profile information, when that information is updated, then the section must use the latest saved value rather than continuing to rely on an outdated value. |

**Scope distinction:** US-HLT-014 owns the shared body profile data and its maintenance behavior. This story focuses on consistency and propagation across application sections.

---

## 3.10.5 Relationship Integrity and Independent Module Functionality

### US-INT-011 – Maintain Valid Relationships Between Modules

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-055 | Given a user creates a relationship between records in different modules, when the relationship is saved, then the application must ensure that the referenced records exist and belong to the appropriate user account. |
| AC-INT-056 | Given a relationship references an unavailable or deleted record, when the application processes an operation involving that relationship, then it must prevent the relationship from being treated as valid. |
| AC-INT-057 | Given a linked record is deleted, when the deletion succeeds, then the application must remove the affected relationship while preserving other independent records. |
| AC-INT-058 | Given a user updates a linked record, when the update is saved, then the application must preserve other valid relationships unless the user explicitly changes them or the record's deletion requires their removal. |
| AC-INT-059 | Given the application displays linked records, when the user reviews the relationship information, then it must accurately represent the relationships that currently exist. |
| AC-INT-060 | Given an invalid relationship operation is submitted, when the application validates the operation, then it must reject the invalid relationship without corrupting the referenced records. |
| AC-INT-061 | Given a relationship operation fails, when the application handles the failure, then it must not present the relationship as successfully created, updated, or removed. |

### US-INT-012 – Preserve Independent Module Functionality

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-062 | Given two modules have an integration relationship, when the user accesses either module independently, then the application must allow the module's own features to remain usable. |
| AC-INT-063 | Given an integration relationship is removed, when the user accesses either affected module, then the application must preserve the remaining independent records and functionality. |
| AC-INT-064 | Given an integration operation fails, when the application handles the failure, then it must not unintentionally corrupt or disable the independent functionality of either module. |
| AC-INT-065 | Given a user uses a module without creating any cross-module relationships, when they perform its normal operations, then the module must continue to function without requiring an integration relationship. |
| AC-INT-066 | Given one module is temporarily unavailable, when the user accesses another independent module, then the unavailable module must not unnecessarily prevent the other module's independent functionality from operating. |
| AC-INT-067 | Given an integration relationship exists, when the user creates, views, updates, or deletes independent records, then the application must preserve the approved behavior and ownership rules of each module. |

---

## 3.10.6 Cross-Cutting Integration Acceptance Criteria

The following criteria apply across cross-module integration functionality where relevant.

| AC ID | Acceptance Criteria |
|---|---|
| AC-INT-068 | Given an authenticated user performs an integration operation, when the application processes the request, then it must authorize the user to access and modify the involved records. |
| AC-INT-069 | Given records from different modules are linked, when the application stores or retrieves the relationship, then it must maintain the correct association between the intended records. |
| AC-INT-070 | Given an integration operation changes a relationship, when the operation succeeds, then the affected module views must reflect the latest saved relationship state. |
| AC-INT-071 | Given an integration operation fails, when the application handles the failure, then it must preserve the last successfully saved relationship state. |
| AC-INT-072 | Given an integration operation affects multiple modules, when the operation completes, then the application must not leave an unintended partial relationship or inconsistent state. |

---

## 3.10.7 Module-Level Business Rules and Boundaries

| Area | Approved Rule |
|---|---|
| Task and goal linking | Existing tasks are linked to existing goals or milestones; tasks are not duplicated. |
| Task and milestone relationships | Task completion and goal/milestone status remain independent unless a separately approved rule specifies otherwise. |
| Task and scheduled activity linking | Existing tasks are linked to existing scheduled activities; neither record is duplicated. |
| Relationship deletion | Removing a relationship does not delete the independent records. |
| Linked-record deletion | Deleting one linked record removes the relationship while preserving the other independent record. |
| Shopping expense creation | An expense is created only after explicit user confirmation. |
| Expense amount | The actual shopping purchase price is used for the expense, not the estimated price. |
| Duplicate expenses | A shopping purchase must not unintentionally create multiple associated expenses. |
| Shared profile information | One authoritative shared body profile source is maintained. |
| Shared profile ownership | HLT-014 owns shared body profile maintenance; INT-010 covers propagation and consistency across sections. |
| Relationship integrity | Relationships must reference valid records belonging to the appropriate user. |
| Independent functionality | Each module must remain independently usable without requiring cross-module relationships. |

---

## 3.10.8 Items to Confirm During Detailed Design

The following details should be finalized during detailed design rather than assumed in acceptance criteria:

1. **Relationship cardinality:** Whether a task can be linked to multiple goals, multiple milestones, or multiple scheduled activities, and any applicable restrictions.
2. **Relationship management interface:** Exact controls and navigation behavior for creating, viewing, and removing relationships.
3. **Deletion behavior:** Exact confirmation and user-notification behavior when deleting a record that has linked records.
4. **Shopping expense field mapping:** Which shopping purchase fields are copied into the Money Management expense and how missing actual-price information is handled.
5. **Expense retry and concurrency:** Exact behavior for repeated requests, simultaneous requests, and recovery after an uncertain operation result.
6. **Shared profile consumers:** The complete list of application sections that consume shared body profile information and the fields each section uses.
7. **Integration failure handling:** Exact user-facing behavior when one module is unavailable during an integration operation.
8. **Relationship history:** Whether the application needs to retain an audit history of created and removed relationships.

These details should be finalized before creating detailed integration test cases that depend on them.

---

## 3.10.9 Section Completion Summary

| Item | Count |
|---|---:|
| User stories covered | 12 |
| Story-specific acceptance criteria | 67 |
| Cross-cutting acceptance criteria | 5 |
| **Total acceptance criteria** | **72** |
| Must Have stories | 12 |
| MVP stories | 12 |

**Acceptance Criteria ID Range:** `AC-INT-001` to `AC-INT-072`

**Status:** Draft for review

**Traceability:** Every story-specific acceptance criterion is mapped to its corresponding Cross-Module Integration user story. Cross-cutting criteria apply to the integration module as a whole.

---

## Section 3 Completion Summary

All ten application modules and shared capabilities have now been covered under Section 3 – Acceptance Criteria by Application Module.

The next document section is:

**Section 4 – Positive Scenarios**

This section will consolidate the positive behavior already defined in the module-specific acceptance criteria. It should not create duplicate acceptance criteria or introduce new business rules.