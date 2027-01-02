## 4.7 Shopping Management

The Shopping Management module allows registered users to create and organize shopping lists, manage individual items, record estimated and actual purchase prices, and track shopping progress.

It also supports integration with Money Management by allowing users to create an expense from an item's actual purchase price after explicit confirmation.

All user stories in this section are included in the MVP with Must Have priority.

### 4.7.1 Create a Shopping List

**User Story ID:** US-SHP-001

**Title:** Create a Shopping List

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-001

**User Story:**

As a registered user,  
I want to create a shopping list,  
So that I can organize the items I plan to purchase.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully create a shopping list
Given the registered user is logged in
When the user enters valid shopping list information
And saves the shopping list
Then the system shall create the shopping list
And make it available in the user's shopping lists

Scenario: Create a shopping list with a name
Given the registered user is creating a shopping list
When the user provides a valid list name
Then the system shall save the list with the provided name

Scenario: Attempt to create a shopping list with invalid information
Given the registered user is creating a shopping list
When the user submits invalid or missing required information
Then the system shall display appropriate validation feedback
And shall not create an invalid shopping list
```

**Dependencies:** User authentication and authorization.

---

### 4.7.2 View Shopping Lists

**User Story ID:** US-SHP-002

**Title:** View Shopping Lists

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-002, SHP-FR-020, SHP-FR-021

**User Story:**

As a registered user,  
I want to view my shopping lists,  
So that I can review my shopping plans and their current progress.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View existing shopping lists
Given the registered user has created shopping lists
When the user opens Shopping Management
Then the system shall display the user's shopping lists
And display the current status of each list

Scenario: View shopping list progress information
Given the user has existing shopping lists
When the shopping lists are displayed
Then the system shall display the purchased and remaining item counts for each list

Scenario: View shopping lists when none exist
Given the registered user has not created any shopping lists
When the user opens Shopping Management
Then the system shall display an appropriate empty state
And provide an option to create a shopping list
```

**Dependencies:** US-SHP-001.

---

### 4.7.3 Edit Shopping List Information

**User Story ID:** US-SHP-003

**Title:** Edit Shopping List Information

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-003

**User Story:**

As a registered user,  
I want to edit my shopping list information,  
So that I can keep my shopping lists up to date.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully update a shopping list
Given the user has an existing shopping list
When the user updates its editable information
And saves the changes
Then the system shall update the shopping list
And display the updated information

Scenario: Attempt to save invalid shopping list information
Given the user is editing a shopping list
When the user enters invalid information
And attempts to save the changes
Then the system shall display appropriate validation feedback
And shall not save invalid information

Scenario: Edit a shopping list without changing its existing items
Given the user has a shopping list containing items
When the user updates the shopping list information
Then the system shall preserve its existing items and their recorded statuses
```

**Dependencies:** US-SHP-001.

---

### 4.7.4 Delete a Shopping List

**User Story ID:** US-SHP-004

**Title:** Delete a Shopping List

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-004, SHP-FR-022

**User Story:**

As a registered user,  
I want to delete a shopping list,  
So that I can remove lists that I no longer need.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully delete a shopping list
Given the user has an existing shopping list
When the user requests to delete the list
And confirms the deletion
Then the system shall delete the selected shopping list
And it shall no longer appear in the user's shopping lists

Scenario: Cancel shopping list deletion
Given the user has requested to delete a shopping list
When the user cancels the deletion
Then the system shall retain the shopping list
And preserve its existing information and items

Scenario: Prevent deletion without confirmation
Given the user has requested to delete a shopping list
When the user has not confirmed the deletion
Then the system shall not delete the shopping list
```

**Dependencies:** US-SHP-001.

---

### 4.7.5 Assign a Category to a Shopping List

**User Story ID:** US-SHP-005

**Title:** Assign a Category to a Shopping List

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-005

**User Story:**

As a registered user,  
I want to assign a predefined category to a shopping list,  
So that I can organize my shopping lists by purpose.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Assign a predefined category to a shopping list
Given the user is creating or editing a shopping list
When the user selects a predefined category
And saves the shopping list
Then the system shall save the selected category

Scenario: Display available shopping list categories
Given the user is creating or editing a shopping list
When the user opens the category selector
Then the system shall display the predefined categories
And include Groceries, Electronics, Clothing, Home & Kitchen, Personal Care, and Other

Scenario: Update an existing shopping list category
Given the user has a shopping list with an assigned category
When the user selects a different predefined category
And saves the changes
Then the system shall update the shopping list category
```

**Dependencies:** US-SHP-001, US-SHP-003.

---

### 4.7.6 Add Items to a Shopping List

**User Story ID:** US-SHP-006

**Title:** Add Items to a Shopping List

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-006, SHP-FR-010, SHP-FR-011, SHP-FR-012, SHP-FR-014

**User Story:**

As a registered user,  
I want to add items to my shopping list with relevant details,  
So that I can maintain an organized record of the items I need to purchase.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully add an item to a shopping list
Given the user has an existing shopping list
When the user enters valid item information
And saves the item
Then the system shall add the item to the selected shopping list
And assign its initial status as Pending

Scenario: Specify item quantity
Given the user is adding an item to a shopping list
When the user enters a valid quantity
And saves the item
Then the system shall store the specified quantity

Scenario: Assign an item category
Given the user is adding an item to a shopping list
When the user selects an available item category
And saves the item
Then the system shall store the selected item category

Scenario: Enter an estimated purchase price
Given the user is adding an item to a shopping list
When the user enters an estimated purchase price
And saves the item
Then the system shall store the estimated purchase price

Scenario: Add an item without an estimated purchase price
Given the user is adding an item to a shopping list
When the user does not provide an estimated purchase price
And the remaining required information is valid
Then the system shall allow the item to be saved without an estimated price

Scenario: Attempt to add an item with invalid information
Given the user is adding an item to a shopping list
When the user submits invalid or missing required information
Then the system shall display appropriate validation feedback
And shall not save the invalid item
```

**Dependencies:** US-SHP-001.

---

### 4.7.7 View Shopping List Items

**User Story ID:** US-SHP-007

**Title:** View Shopping List Items

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-007, SHP-FR-010, SHP-FR-011, SHP-FR-012, SHP-FR-013, SHP-FR-014, SHP-FR-015

**User Story:**

As a registered user,  
I want to view the items in a shopping list,  
So that I can review their details and purchase statuses.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View items in an existing shopping list
Given the user has a shopping list containing items
When the user opens the shopping list
Then the system shall display its items
And display the available information for each item

Scenario: View item purchase information
Given the shopping list contains items
When the user views the item details
Then the system shall display each item's purchase status
And display its quantity and available price information

Scenario: View a shopping list without items
Given the user has an existing shopping list without items
When the user opens the shopping list
Then the system shall display an appropriate empty state
And provide an option to add items
```

**Dependencies:** US-SHP-001, US-SHP-006.

---

### 4.7.8 Edit Shopping List Items

**User Story ID:** US-SHP-008

**Title:** Edit Shopping List Items

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-008, SHP-FR-010, SHP-FR-011, SHP-FR-012, SHP-FR-013

**User Story:**

As a registered user,  
I want to edit the information of items in my shopping list,  
So that I can update item details when my shopping requirements change.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully update shopping item information
Given the user has an existing shopping list item
When the user updates its editable information
And saves the changes
Then the system shall update the selected item
And display the updated information

Scenario: Update item quantity
Given the user is editing a shopping list item
When the user changes its quantity to a valid value
And saves the changes
Then the system shall store the updated quantity

Scenario: Update estimated purchase price
Given the user is editing a shopping list item
When the user changes its estimated purchase price
And saves the changes
Then the system shall store the updated estimated price

Scenario: Record actual purchase price
Given the user has an existing shopping list item
When the user enters its actual purchase price
And saves the changes
Then the system shall store the actual purchase price

Scenario: Update item category
Given the user is editing a shopping list item
When the user selects a different available item category
And saves the changes
Then the system shall update the item's category

Scenario: Attempt to save invalid item information
Given the user is editing a shopping list item
When the user submits invalid information
Then the system shall display appropriate validation feedback
And shall not save invalid information
```

**Dependencies:** US-SHP-006.

---

### 4.7.9 Remove Items from a Shopping List

**User Story ID:** US-SHP-009

**Title:** Remove Items from a Shopping List

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-009

**User Story:**

As a registered user,  
I want to remove items from my shopping list,  
So that I can eliminate items that I no longer plan to purchase.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully remove an item
Given the user has an existing shopping list item
When the user requests to remove the item
And confirms the removal
Then the system shall remove the selected item from the shopping list

Scenario: Cancel item removal
Given the user has requested to remove a shopping list item
When the user cancels the removal
Then the system shall retain the item
And preserve its existing information and status

Scenario: Recalculate shopping list status after item removal
Given the shopping list contains multiple items
When the user removes an item
Then the system shall recalculate the shopping list status based on the remaining items
And update the purchased and remaining item counts
```

**Dependencies:** US-SHP-006, US-SHP-010, US-SHP-011, US-SHP-012.

---

### 4.7.10 Track Item Purchase Status

**User Story ID:** US-SHP-010

**Title:** Track Item Purchase Status

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-014, SHP-FR-015

**User Story:**

As a registered user,  
I want to update the purchase status of individual shopping list items,  
So that I can track which items I have purchased and which items are still pending.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Assign Pending status to a newly added item
Given the user adds a new item to a shopping list
When the item is successfully saved
Then the system shall assign its status as Pending

Scenario: Mark an item as Purchased
Given the user has an item with Pending status
When the user updates its purchase status to Purchased
Then the system shall save the updated status
And display the item as Purchased

Scenario: Change a Purchased item back to Pending
Given the user has an item with Purchased status
When the user changes its status to Pending
Then the system shall update the item's status
And recalculate the shopping list status

Scenario: Preserve purchase information when viewing an item
Given an item has been marked as Purchased
When the user views the shopping list
Then the system shall display the item's Purchased status
And retain its recorded actual purchase price, if available
```

**Dependencies:** US-SHP-006, US-SHP-007, US-SHP-011.

---

### 4.7.11 Automatically Update Shopping List Status

**User Story ID:** US-SHP-011

**Title:** Automatically Update Shopping List Status

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-016, SHP-FR-017, SHP-FR-018, SHP-FR-019

**User Story:**

As a registered user,  
I want the status of my shopping list to update automatically based on its item purchase statuses,  
So that I can understand the overall progress of my shopping without manually updating the list status.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Set shopping list status to Pending
Given the shopping list contains items
And none of its items have been marked as Purchased
When the system calculates the shopping list status
Then the shopping list status shall be Pending

Scenario: Set shopping list status to In Progress
Given the shopping list contains multiple items
And at least one item is Purchased
And at least one item remains Pending
When the system calculates the shopping list status
Then the shopping list status shall be In Progress

Scenario: Set shopping list status to Completed
Given the shopping list contains items
And all items have been marked as Purchased
When the system calculates the shopping list status
Then the shopping list status shall be Completed

Scenario: Recalculate status after adding an item to a completed list
Given the shopping list status is Completed
When the user adds a new item to the shopping list
Then the new item shall have Pending status
And the shopping list status shall change to In Progress

Scenario: Recalculate status after changing an item to Pending
Given the shopping list status is Completed
When the user changes one purchased item's status to Pending
Then the system shall recalculate the shopping list status
And change it to In Progress when other items remain Purchased

Scenario: Recalculate status after removing an item
Given the shopping list contains items with different purchase statuses
When the user removes an item
Then the system shall recalculate the shopping list status using the remaining items
```

**Dependencies:** US-SHP-006, US-SHP-009, US-SHP-010.

---

### 4.7.12 View Shopping List Progress and Purchase Summary

**User Story ID:** US-SHP-012

**Title:** View Shopping List Progress and Purchase Summary

**Module:** Shopping Management

**Related Functional Requirements:** SHP-FR-020, SHP-FR-021, SHP-FR-022

**User Story:**

As a registered user,  
I want to view the status and purchase summary of my shopping lists,  
So that I can monitor shopping progress and identify the items that remain to be purchased.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View shopping list status
Given the user has an existing shopping list
When the user views the shopping list
Then the system shall display its current status
And the displayed status shall reflect the purchase statuses of its items

Scenario: View purchased and remaining item counts
Given the shopping list contains items
When the user views its purchase summary
Then the system shall display the number of purchased items
And display the number of remaining items

Scenario: View progress after updating an item status
Given the user has updated an item's purchase status
When the shopping list summary is displayed
Then the system shall reflect the updated item status
And display recalculated purchase counts and list status

Scenario: Retain shopping list information
Given the user has created a shopping list
When the user revisits Shopping Management
Then the system shall retain the shopping list and its recorded status
Unless the user has deleted the shopping list
```

**Dependencies:** US-SHP-002, US-SHP-007, US-SHP-010, US-SHP-011.

---

### 4.7.13 Shopping Management Integration Notes

The following integration behaviours are related to Shopping Management but are documented in Section 4.10 – Cross-Module Integration.

- **Shopping purchase to expense:** When an item has an actual purchase price, the system may offer the user an option to create an expense in Money Management.
- **User confirmation:** The system must obtain explicit user confirmation before creating the expense.
- **Duplicate prevention:** The system must prevent unintended duplicate expenses for the same shopping purchase.
- **Relationship tracking:** The system must maintain a relationship between the shopping purchase and the corresponding expense where one is created.
- **Independent functionality:** Shopping Management must remain usable even when the user does not create a related financial expense.

These integration behaviours are covered by the relevant Cross-Module Integration user stories.

### 4.7.14 Section Summary

| Item | Details |
|---|---|
| Module | Shopping Management |
| Total User Stories | 12 |
| Must Have | 12 |
| Should Have | 0 |
| Could Have | 0 |
| MVP | 12 |
| Future | 0 |
| Requirement Coverage | SHP-FR-001 to SHP-FR-022 |

All approved Shopping Management functional requirements are covered by the user stories in this section.