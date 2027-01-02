## 3.7 Shopping Management

### 3.7.1 Module Overview

The Shopping Management module allows registered users to create and manage shopping lists, organize shopping items, track purchases, and review shopping progress.

The module supports:

- Creating, viewing, editing, and deleting shopping lists.
- Assigning categories to shopping lists.
- Adding, viewing, editing, and removing shopping items.
- Maintaining item quantities and categories.
- Recording estimated and actual item prices.
- Tracking whether individual items have been purchased.
- Automatically updating shopping list status based on item purchase statuses.
- Viewing shopping progress and purchase summaries.
- Integrating confirmed shopping purchases with Money Management without creating duplicate expenses.

The acceptance criteria ensure that item-level purchase statuses and shopping-list-level statuses remain consistent.

### 3.7.2 US-SHP-001 – Create Shopping List

**User Story:** As a registered user, I want to create a shopping list so that I can organize the items I need to purchase.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-001 – Successfully Create a Shopping List

**Scenario:** User creates a shopping list using valid information.

**Preconditions:**
- User is authenticated.
- Shopping Management functionality is available.

**Acceptance Criteria:**

```gherkin id="g1qv0a"
Given the user is accessing Shopping Management
When the user enters valid shopping list information
And submits the shopping list
Then the system validates the submitted information
And saves the shopping list successfully
And makes it available in the shopping lists section
```

**Expected Result:** The shopping list is created successfully.

#### AC-SHP-002 – Prevent Shopping List Creation Without Required Information

**Scenario:** User attempts to create a shopping list without required information.

**Acceptance Criteria:**

```gherkin id="8x6j2w"
Given the user is creating a shopping list
When the user leaves a required field empty
And attempts to save the list
Then the system prevents the list from being saved
And identifies the missing required information
```

**Expected Result:** A shopping list cannot be created without its required information.

#### AC-SHP-003 – Preserve Entered Shopping List Information

**Scenario:** User creates a shopping list using valid information.

**Acceptance Criteria:**

```gherkin id="4y6p8n"
Given the user has entered valid shopping list information
When the user successfully saves the list
Then the system stores the submitted information correctly
And displays the saved information when the list is viewed
```

**Expected Result:** Submitted shopping list information is retained correctly.

#### AC-SHP-004 – Assign an Initial Shopping List Status

**Scenario:** User creates a shopping list without purchased items.

**Acceptance Criteria:**

```gherkin id="2w8k5m"
Given the user creates a new shopping list
And the list contains no purchased items
When the list is successfully saved
Then the system maintains the list's status according to the approved item-based status rules
```

**Expected Result:** The initial list status is consistent with its item purchase state.

---

### 3.7.3 US-SHP-002 – View Shopping Lists

**User Story:** As a registered user, I want to view my shopping lists so that I can review the shopping activities I have organized.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-005 – Successfully View Shopping Lists

**Scenario:** User views previously created shopping lists.

**Acceptance Criteria:**

```gherkin id="3u6y1c"
Given the user has previously created shopping lists
When the user opens Shopping Management
Then the system retrieves the user's saved shopping lists
And displays the available list information
```

**Expected Result:** The user can view previously created shopping lists.

#### AC-SHP-006 – View Individual Shopping List Details

**Scenario:** User opens a particular shopping list.

**Acceptance Criteria:**

```gherkin id="7m2p9d"
Given the user has an existing shopping list
When the user selects that list
Then the system displays its saved information
Including its available category, status, and shopping items
```

**Expected Result:** The selected shopping list's details are displayed correctly.

#### AC-SHP-007 – Display an Empty State When No Shopping Lists Exist

**Scenario:** User has not created any shopping lists.

**Acceptance Criteria:**

```gherkin id="5n8q3r"
Given the user has no saved shopping lists
When the user opens Shopping Management
Then the system displays an appropriate empty state
And does not display fabricated shopping list information
```

**Expected Result:** An appropriate empty state is displayed.

#### AC-SHP-008 – Display Updated Shopping List Information

**Scenario:** User views shopping lists after updating a list or its items.

**Acceptance Criteria:**

```gherkin id="9v4b6x"
Given the user has updated a shopping list or its items
When the user views Shopping Management
Then the system displays the latest saved information
And reflects the current shopping list status
```

**Expected Result:** The shopping list view reflects the latest saved information.

---

### 3.7.4 US-SHP-003 – Edit Shopping List

**User Story:** As a registered user, I want to edit my shopping lists so that I can update their information when my shopping requirements change.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-009 – Successfully Update a Shopping List

**Scenario:** User edits an existing shopping list.

**Acceptance Criteria:**

```gherkin id="3f6w2k"
Given the user has an existing shopping list
When the user changes its editable information
And saves the changes using valid information
Then the system updates the existing shopping list
And displays the updated information
```

**Expected Result:** The shopping list is updated successfully.

#### AC-SHP-010 – Reject Invalid Shopping List Updates

**Scenario:** User submits an invalid shopping list update.

**Acceptance Criteria:**

```gherkin id="8q1m5z"
Given the user is editing a shopping list
When the user submits information that fails applicable validation
Then the system rejects the update
And identifies the applicable validation issue
And preserves the previously saved list information
```

**Expected Result:** Invalid updates do not overwrite valid saved information.

#### AC-SHP-011 – Preserve Unchanged Shopping List Information

**Scenario:** User updates only selected shopping list information.

**Acceptance Criteria:**

```gherkin id="1p7d4v"
Given the user has an existing shopping list
When the user changes only selected list information
And saves the valid changes
Then the system updates the changed information
And preserves the unchanged information
```

**Expected Result:** Updating one part of a shopping list does not unintentionally remove other information.

#### AC-SHP-012 – Handle Updates to Unavailable Shopping Lists

**Scenario:** User attempts to update an unavailable shopping list.

**Acceptance Criteria:**

```gherkin id="6t3h9j"
Given the requested shopping list is unavailable
When the user attempts to update it
Then the system rejects the update
And provides appropriate feedback
```

**Expected Result:** An unavailable shopping list cannot be updated.

---

### 3.7.5 US-SHP-004 – Delete Shopping List

**User Story:** As a registered user, I want to delete shopping lists so that I can remove lists that I no longer need.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-013 – Successfully Delete a Shopping List

**Scenario:** User deletes an existing shopping list.

**Acceptance Criteria:**

```gherkin id="7z4n2a"
Given the user has an existing shopping list
When the user confirms the deletion
Then the system deletes the selected shopping list
And removes it from the active shopping lists
```

**Expected Result:** The selected shopping list is deleted successfully.

#### AC-SHP-014 – Cancel Shopping List Deletion

**Scenario:** User cancels shopping list deletion.

**Acceptance Criteria:**

```gherkin id="2k9w5b"
Given the user has selected a shopping list for deletion
When the user cancels the deletion operation
Then the system does not delete the shopping list
And preserves its existing information and items
```

**Expected Result:** Cancelling deletion preserves the shopping list.

#### AC-SHP-015 – Handle Deletion of an Unavailable Shopping List

**Scenario:** User attempts to delete an unavailable shopping list.

**Acceptance Criteria:**

```gherkin id="4m8c1y"
Given the requested shopping list is unavailable
When the user attempts to delete it
Then the system handles the request appropriately
And does not falsely report successful deletion
```

**Expected Result:** An unsuccessful deletion operation is communicated appropriately.

#### AC-SHP-016 – Maintain Related Financial Record Integrity

**Scenario:** User deletes a shopping list containing items associated with recorded expenses.

**Acceptance Criteria:**

```gherkin id="9h2x6q"
Given the shopping list has an item associated with a Money Management expense
When the user deletes the shopping list
Then the system handles the shopping list deletion
And does not unintentionally delete the independently maintained financial expense
And does not leave invalid active shopping-to-expense relationships
```

**Expected Result:** Deleting a shopping list does not unintentionally delete independently maintained financial records.

---

### 3.7.6 US-SHP-005 – Assign Category to Shopping List

**User Story:** As a registered user, I want to assign categories to my shopping lists so that I can organize different types of shopping activities.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-017 – Display Available Shopping List Categories

**Scenario:** User accesses shopping list category options.

**Acceptance Criteria:**

```gherkin id="8b3q7w"
Given the user is creating or editing a shopping list
When the user accesses category options
Then the system displays the approved predefined categories
Including Groceries, Electronics, Clothing, Home & Kitchen, Personal Care, and Other
```

**Expected Result:** All approved shopping list categories are available.

#### AC-SHP-018 – Assign a Category to a Shopping List

**Scenario:** User selects a category for a shopping list.

**Acceptance Criteria:**

```gherkin id="5y1n8d"
Given the user is creating or editing a shopping list
When the user selects an available category
And saves the list
Then the system associates the selected category with the shopping list
And displays the assigned category when the list is viewed
```

**Expected Result:** The selected category is saved correctly.

#### AC-SHP-019 – Update an Assigned Shopping List Category

**Scenario:** User changes the category of an existing shopping list.

**Acceptance Criteria:**

```gherkin id="3c7m2p"
Given the user has an existing shopping list with an assigned category
When the user selects another available category
And saves the changes
Then the system updates the category association
And displays the latest selected category
```

**Expected Result:** The shopping list is associated with the newly selected category.

#### AC-SHP-020 – Handle Shopping Lists Without a Category

**Scenario:** User maintains a shopping list without an assigned category.

**Acceptance Criteria:**

```gherkin id="6w9r4a"
Given the user has a shopping list without an assigned category
When the user views the shopping list
Then the system displays the list correctly
And does not prevent access because the category is unassigned
```

**Expected Result:** A category is not required for general shopping list access unless separately specified as required.

---

### 3.7.7 US-SHP-006 – Add Items to Shopping List

**User Story:** As a registered user, I want to add items to my shopping lists so that I can record what I need to purchase.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-021 – Successfully Add an Item

**Scenario:** User adds a valid shopping item.

**Acceptance Criteria:**

```gherkin id="4x8p2j"
Given the user has an existing shopping list
When the user enters valid item information
And submits the item
Then the system saves the item
And associates it with the selected shopping list
```

**Expected Result:** The item is successfully added to the selected shopping list.

#### AC-SHP-022 – Prevent Adding an Item Without Required Information

**Scenario:** User submits an item without required information.

**Acceptance Criteria:**

```gherkin id="7n3v9c"
Given the user is adding an item to a shopping list
When the user leaves a required field empty
And attempts to save the item
Then the system prevents the item from being saved
And identifies the missing required information
```

**Expected Result:** An item cannot be saved without its required information.

#### AC-SHP-023 – Maintain Item Quantity

**Scenario:** User enters an item quantity.

**Acceptance Criteria:**

```gherkin id="1a6d8k"
Given the user is adding or editing a shopping item
When the user enters a valid quantity
And saves the item
Then the system stores the quantity correctly
And displays it with the item information
```

**Expected Result:** The entered item quantity is retained correctly.

#### AC-SHP-024 – Maintain Item Category

**Scenario:** User assigns a category to a shopping item.

**Acceptance Criteria:**

```gherkin id="9r2f5m"
Given the user is adding or editing a shopping item
When the user assigns an available item category
And saves the item
Then the system stores the item category
And displays it with the item information
```

**Expected Result:** Item category information is maintained correctly.

#### AC-SHP-025 – Maintain Estimated Item Price

**Scenario:** User enters an estimated item price.

**Acceptance Criteria:**

```gherkin id="3k8w1q"
Given the user is adding or editing a shopping item
When the user enters a valid estimated price
And saves the item
Then the system stores the estimated price
And makes it available when the item is reviewed
```

**Expected Result:** Estimated item prices are retained correctly.

#### AC-SHP-026 – Maintain Actual Item Price

**Scenario:** User records the actual price of an item.

**Acceptance Criteria:**

```gherkin id="5p1x7n"
Given the user has an existing shopping item
When the user records a valid actual price
And saves the item
Then the system stores the actual price
And makes it available for purchase review
```

**Expected Result:** Actual item prices are retained correctly.

#### AC-SHP-027 – Assign an Initial Purchase Status

**Scenario:** User adds a new item to a shopping list.

**Acceptance Criteria:**

```gherkin id="2m6z9v"
Given the user is adding a new item
When the item is successfully saved
Then the system assigns the initial purchase status as Pending
And displays the item as not yet purchased
```

**Expected Result:** Newly added items begin with Pending purchase status.

#### AC-SHP-028 – Prevent Item Creation Under an Unavailable Shopping List

**Scenario:** User attempts to add an item to an unavailable shopping list.

**Acceptance Criteria:**

```gherkin id="8q4b2d"
Given the selected shopping list is unavailable
When the user attempts to add an item
Then the system rejects the operation
And does not create an item without a valid shopping list association
```

**Expected Result:** Items cannot be created under unavailable shopping lists.

---

### 3.7.8 US-SHP-007 – View Shopping List Items

**User Story:** As a registered user, I want to view the items in my shopping lists so that I can review what I need to purchase and what I have already purchased.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-029 – Successfully View Shopping Items

**Scenario:** User views items in a shopping list.

**Acceptance Criteria:**

```gherkin id="6b2n8x"
Given the user has a shopping list containing items
When the user opens that shopping list
Then the system retrieves the associated items
And displays their available information
```

**Expected Result:** The user can view all available items in the selected shopping list.

#### AC-SHP-030 – Display Item Details

**Scenario:** User reviews a shopping item.

**Acceptance Criteria:**

```gherkin id="1v7c3m"
Given the user has an existing shopping item
When the user views the item
Then the system displays its saved information
Including its quantity, category, available prices, and purchase status
```

**Expected Result:** The shopping item details are displayed correctly.

#### AC-SHP-031 – Display an Empty State When No Items Exist

**Scenario:** User opens a shopping list without items.

**Acceptance Criteria:**

```gherkin id="9d4k6w"
Given the user has an existing shopping list without items
When the user opens the list
Then the system displays an appropriate empty state
And does not display fabricated shopping items
```

**Expected Result:** An appropriate empty state is displayed.

#### AC-SHP-032 – Reflect Updated Item Information

**Scenario:** User views items after adding or editing an item.

**Acceptance Criteria:**

```gherkin id="4q8m1z"
Given the user has added or updated a shopping item
When the user views the associated shopping list
Then the system displays the latest saved item information
```

**Expected Result:** Item information reflects the latest successful changes.

---

### 3.7.9 US-SHP-008 – Edit Shopping Items

**User Story:** As a registered user, I want to edit shopping items so that I can update item details when my shopping requirements change.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-033 – Successfully Update a Shopping Item

**Scenario:** User edits an existing shopping item.

**Acceptance Criteria:**

```gherkin id="7c2m9v"
Given the user has an existing shopping item
When the user changes its editable information
And saves the valid changes
Then the system updates the existing item
And displays the updated information
```

**Expected Result:** The shopping item is updated successfully.

#### AC-SHP-034 – Reject Invalid Shopping Item Updates

**Scenario:** User submits invalid shopping item information.

**Acceptance Criteria:**

```gherkin id="2x5n8q"
Given the user is editing a shopping item
When the user submits information that fails applicable validation
Then the system rejects the update
And identifies the applicable validation issue
And preserves the previously saved item information
```

**Expected Result:** Invalid updates do not overwrite valid saved item information.

#### AC-SHP-035 – Preserve Unchanged Shopping Item Information

**Scenario:** User changes only selected item details.

**Acceptance Criteria:**

```gherkin id="5m9r3b"
Given the user has an existing shopping item
When the user changes only selected item information
And saves the valid changes
Then the system updates the changed information
And preserves the unchanged information
```

**Expected Result:** Updating one item detail does not unintentionally remove other information.

#### AC-SHP-036 – Update Item Quantity and Price Information

**Scenario:** User changes an item's quantity or price.

**Acceptance Criteria:**

```gherkin id="8w1p6d"
Given the user has an existing shopping item
When the user updates its quantity or price information
And saves the valid changes
Then the system stores the latest values
And displays the updated information
```

**Expected Result:** Quantity and price changes are maintained correctly.

#### AC-SHP-037 – Handle Updates to Unavailable Items

**Scenario:** User attempts to update an unavailable shopping item.

**Acceptance Criteria:**

```gherkin id="3z7k4n"
Given the requested shopping item is unavailable
When the user attempts to update it
Then the system rejects the update
And provides appropriate feedback
```

**Expected Result:** An unavailable shopping item cannot be updated.

#### AC-SHP-038 – Recalculate Shopping List Status After Item Updates

**Scenario:** User changes an item's purchase status while editing it.

**Acceptance Criteria:**

```gherkin id="6h2q9x"
Given the user has a shopping list containing multiple items
When the user updates an item's purchase status
Then the system recalculates the shopping list status
And reflects the updated item purchase state
```

**Expected Result:** The shopping list status remains consistent with its items.

---

### 3.7.10 US-SHP-009 – Remove Items From Shopping List

**User Story:** As a registered user, I want to remove items from my shopping lists so that I can remove items that I no longer need.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-039 – Successfully Remove a Shopping Item

**Scenario:** User removes an item from a shopping list.

**Acceptance Criteria:**

```gherkin id="9n3b5x"
Given the user has an existing shopping item
When the user confirms the removal
Then the system removes the selected item from the shopping list
And no longer displays it as an active item
```

**Expected Result:** The selected shopping item is removed successfully.

#### AC-SHP-040 – Cancel Shopping Item Removal

**Scenario:** User cancels item removal.

**Acceptance Criteria:**

```gherkin id="1q6v8m"
Given the user has selected a shopping item for removal
When the user cancels the removal operation
Then the system does not remove the item
And preserves its existing information
```

**Expected Result:** Cancelling removal preserves the shopping item.

#### AC-SHP-041 – Handle Removal of an Unavailable Item

**Scenario:** User attempts to remove an unavailable item.

**Acceptance Criteria:**

```gherkin id="4p9w2c"
Given the requested shopping item is unavailable
When the user attempts to remove it
Then the system handles the request appropriately
And does not falsely report successful removal
```

**Expected Result:** An unsuccessful removal operation is communicated appropriately.

#### AC-SHP-042 – Recalculate Shopping List Status After Item Removal

**Scenario:** User removes an item from a shopping list.

**Acceptance Criteria:**

```gherkin id="7m3d1z"
Given the user has a shopping list containing multiple items
When the user successfully removes an item
Then the system recalculates the shopping list status
And updates the remaining item and purchase counts
```

**Expected Result:** The shopping list status and summary reflect the remaining items.

---

### 3.7.11 US-SHP-010 – Track Item Purchase Status

**User Story:** As a registered user, I want to track whether individual shopping items have been purchased so that I can monitor my shopping progress.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-043 – Display Initial Pending Purchase Status

**Scenario:** User views a newly created shopping item.

**Acceptance Criteria:**

```gherkin id="2c8m5v"
Given the user has added a new shopping item
When the user views the item
Then the system displays its purchase status as Pending
```

**Expected Result:** Newly created items are displayed as Pending.

#### AC-SHP-044 – Mark an Item as Purchased

**Scenario:** User marks an item as purchased.

**Acceptance Criteria:**

```gherkin id="5x1q9b"
Given the user has an existing Pending shopping item
When the user marks the item as Purchased
Then the system updates its purchase status
And displays the item as Purchased
```

**Expected Result:** The item is marked as Purchased successfully.

#### AC-SHP-045 – Update a Purchased Item Back to Pending

**Scenario:** User changes an item's purchase status from Purchased to Pending.

**Acceptance Criteria:**

```gherkin id="8r4n2d"
Given the user has an item marked as Purchased
When the user changes its status to Pending
Then the system updates the purchase status
And displays the item as Pending
```

**Expected Result:** The purchase status can be corrected when necessary.

#### AC-SHP-046 – Maintain Purchase Status Independently for Each Item

**Scenario:** User updates the purchase status of one item.

**Acceptance Criteria:**

```gherkin id="3v7m1k"
Given the user has multiple items in a shopping list
When the user changes the purchase status of one item
Then the system updates only the selected item
And preserves the purchase statuses of other items
```

**Expected Result:** Each item's purchase status is maintained independently.

#### AC-SHP-047 – Update Shopping List Status After Purchase Changes

**Scenario:** User changes item purchase statuses.

**Acceptance Criteria:**

```gherkin id="6p2z9w"
Given the user has a shopping list containing multiple items
When the user changes one or more item purchase statuses
Then the system recalculates the shopping list status
And displays the appropriate overall status
```

**Expected Result:** The shopping list status reflects its current item purchase statuses.

#### AC-SHP-048 – Prevent Invalid Purchase Status Values

**Scenario:** User submits an unsupported purchase status.

**Acceptance Criteria:**

```gherkin id="9k4b2x"
Given the user is updating an item's purchase status
When an unsupported status value is submitted
Then the system rejects the invalid update
And preserves the previously saved purchase status
```

**Expected Result:** Only supported purchase statuses can be saved.

---

### 3.7.12 US-SHP-011 – Automatically Update Shopping List Status

**User Story:** As a registered user, I want my shopping list status to update automatically based on item purchase statuses so that I can understand the overall progress of each list without manually updating it.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-049 – Display Pending Status When No Items Are Purchased

**Scenario:** User has a shopping list containing items, none of which are purchased.

**Acceptance Criteria:**

```gherkin id="4n7w2q"
Given the shopping list contains one or more items
And none of the items are marked as Purchased
When the system evaluates the list status
Then the system assigns the list status as Pending
```

**Expected Result:** A list with no purchased items is marked as Pending.

#### AC-SHP-050 – Display In Progress Status When Some Items Are Purchased

**Scenario:** User has purchased some but not all items.

**Acceptance Criteria:**

```gherkin id="1m5x8c"
Given the shopping list contains multiple items
And at least one item is Purchased
And at least one item is Pending
When the system evaluates the list status
Then the system assigns the list status as In Progress
```

**Expected Result:** A partially completed shopping list is marked as In Progress.

#### AC-SHP-051 – Display Completed Status When All Items Are Purchased

**Scenario:** User purchases all items in a shopping list.

**Acceptance Criteria:**

```gherkin id="7q2d9v"
Given the shopping list contains one or more items
And all items are marked as Purchased
When the system evaluates the list status
Then the system assigns the list status as Completed
```

**Expected Result:** A shopping list with all items purchased is marked as Completed.

#### AC-SHP-052 – Automatically Recalculate Status After Adding an Item

**Scenario:** User adds a new Pending item to a shopping list.

**Acceptance Criteria:**

```gherkin id="3b8n5m"
Given the shopping list is currently Completed
When the user adds a new item
And the new item receives its initial Pending status
Then the system recalculates the shopping list status
And updates it to In Progress when previously purchased items remain
```

**Expected Result:** Adding a Pending item to a completed list changes the overall status to In Progress.

#### AC-SHP-053 – Automatically Recalculate Status After Changing Item Status

**Scenario:** User changes an item from Purchased to Pending or Pending to Purchased.

**Acceptance Criteria:**

```gherkin id="6w1p4r"
Given the shopping list contains multiple items
When the user changes an item's purchase status
Then the system recalculates the list status
And applies the approved status rules
```

**Expected Result:** The overall status changes automatically according to the updated item statuses.

#### AC-SHP-054 – Automatically Recalculate Status After Removing an Item

**Scenario:** User removes an item from a shopping list.

**Acceptance Criteria:**

```gherkin id="9c3m7x"
Given the shopping list contains multiple items
When the user removes an item
Then the system recalculates the list status
And uses the remaining items to determine the status
```

**Expected Result:** The list status reflects the remaining items.

#### AC-SHP-055 – Maintain Consistent Status Across Shopping Views

**Scenario:** User views a shopping list in different application views.

**Acceptance Criteria:**

```gherkin id="2v6k8n"
Given the shopping list has a calculated status
When the user views the list in different relevant application views
Then the system displays the same current status
And does not display conflicting status information
```

**Expected Result:** Shopping list status remains consistent across relevant views.

---

### 3.7.13 US-SHP-012 – View Shopping Progress and Purchase Summary

**User Story:** As a registered user, I want to view shopping progress and purchase summaries so that I can understand how much of my shopping list has been completed and review the associated purchase information.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-SHP-056 – Display Shopping Progress

**Scenario:** User views shopping progress for a list.

**Acceptance Criteria:**

```gherkin id="5z8q1m"
Given the user has a shopping list containing items
When the user views its shopping progress
Then the system displays the current purchase progress
And reflects the latest item purchase statuses
```

**Expected Result:** Shopping progress reflects the current item purchase state.

#### AC-SHP-057 – Display Purchased and Remaining Item Counts

**Scenario:** User reviews item counts.

**Acceptance Criteria:**

```gherkin id="1d4n7x"
Given the user has a shopping list containing items
When the user views its purchase summary
Then the system displays the number of purchased items
And the number of remaining items
And ensures the counts correspond to the current list items
```

**Expected Result:** Purchased and remaining item counts are accurate.

#### AC-SHP-058 – Update Purchase Summary After Item Changes

**Scenario:** User adds, edits, purchases, or removes an item.

**Acceptance Criteria:**

```gherkin id="8p2w6c"
Given the user has a shopping list with an existing purchase summary
When the user successfully changes its items or purchase statuses
Then the system recalculates the purchase summary
And displays the latest counts and progress information
```

**Expected Result:** The purchase summary reflects the latest saved item information.

#### AC-SHP-059 – Display Estimated and Actual Price Information

**Scenario:** User reviews item price information.

**Acceptance Criteria:**

```gherkin id="4m9r2k"
Given the user has shopping items with estimated or actual prices
When the user views the purchase summary
Then the system displays available price information
And distinguishes estimated prices from actual prices
```

**Expected Result:** Estimated and actual prices are represented distinctly.

#### AC-SHP-060 – Reflect Actual Purchase Prices

**Scenario:** User records an actual purchase price that differs from the estimate.

**Acceptance Criteria:**

```gherkin id="7x3q5b"
Given the user has an item with an estimated price
When the user records a different actual price
Then the system retains the actual price separately
And displays the updated actual purchase information
```

**Expected Result:** Actual purchase prices are not incorrectly replaced by estimated prices.

#### AC-SHP-061 – Display an Empty State for Lists Without Items

**Scenario:** User views the purchase summary for a shopping list without items.

**Acceptance Criteria:**

```gherkin id="2n6v9d"
Given the user has a shopping list without items
When the user opens its purchase summary
Then the system displays an appropriate empty or not-yet-available summary state
And does not display fabricated item counts or progress
```

**Expected Result:** An empty shopping list does not display misleading progress information.

#### AC-SHP-062 – Maintain Summary Consistency With Shopping List Status

**Scenario:** User views the purchase summary and overall list status.

**Acceptance Criteria:**

```gherkin id="9w1k4p"
Given the shopping list has a calculated status and purchase summary
When the user views both
Then the system ensures the summary reflects the same item information
And the overall status follows the approved status calculation rules
```

**Expected Result:** Purchase summary and overall shopping list status remain consistent.

---

### 3.7.14 Module-Level Business and Validation Rules

The following rules apply to the Shopping Management module.

#### Shopping List Rules

1. Users must be able to create, view, edit, and delete shopping lists.
2. Shopping lists must contain their required information.
3. Invalid shopping list information must not be saved.
4. Updating a list must preserve unchanged information.
5. Deleting a list must not unintentionally delete independently maintained financial records.
6. Shopping lists must support the approved predefined categories:
   - Groceries
   - Electronics
   - Clothing
   - Home & Kitchen
   - Personal Care
   - Other

#### Shopping Item Rules

7. Users must be able to add, view, edit, and remove shopping items.
8. Items must contain their required information.
9. Item quantity, category, estimated price, and actual price must be maintained where applicable.
10. Newly created items must receive the initial Pending purchase status.
11. Each item's purchase status must be maintained independently.
12. Invalid item information must not be saved.
13. An item must belong to a valid shopping list.

#### Purchase Status Rules

14. Supported item purchase statuses are:
    - Pending
    - Purchased
15. A newly created item must start as Pending.
16. Users must be able to change an item to Purchased.
17. Users must be able to change an item back to Pending.
18. Updating one item's status must not unintentionally change other items.

#### Shopping List Status Rules

19. Shopping list status must be derived from its item purchase statuses.
20. If no items are purchased and the list contains items, the status is Pending.
21. If some but not all items are purchased, the status is In Progress.
22. If all items are purchased and the list contains items, the status is Completed.
23. Adding, removing, or updating an item's purchase status must trigger status recalculation.
24. Shopping list status must remain consistent across relevant application views.

#### Shopping Progress and Summary Rules

25. The system must display purchased and remaining item counts.
26. Purchase summaries must reflect current item information.
27. Estimated and actual prices must be distinguishable.
28. Recording an actual price must not unintentionally overwrite the estimated price.
29. Empty shopping lists must not display fabricated progress or item counts.
30. Purchase summaries and overall shopping list status must remain consistent.

#### Money Management Integration Rules

31. A shopping purchase must not automatically create a Money Management expense without explicit user confirmation.
32. When an expense is created from a shopping purchase, the actual purchase price must be used.
33. The shopping purchase and resulting financial expense must maintain their relationship.
34. Duplicate expenses for the same confirmed shopping purchase must be prevented.
35. Deleting a shopping list must not unintentionally delete an independently maintained financial expense.

---

### 3.7.15 Error and Feedback Requirements

| Scenario | Expected Feedback |
|---|---|
| Successful shopping list creation | Confirmation that the list was created. |
| Missing required list information | Identification of missing information. |
| Invalid shopping list information | Identification of the applicable validation issue. |
| Successful shopping list update | Confirmation that the list was updated. |
| Invalid shopping list update | Explanation of the applicable validation issue. |
| Successful shopping list deletion | Confirmation that the list was deleted. |
| Cancelled list deletion | Indication that the list was not deleted. |
| No shopping lists | Appropriate empty-state information. |
| Successful category assignment | Confirmation that the category was assigned. |
| Invalid item information | Identification of the applicable validation issue. |
| Successful item creation | Confirmation that the item was added. |
| Item without a valid parent list | Appropriate validation feedback. |
| Successful item update | Confirmation that the item was updated. |
| Successful item removal | Confirmation that the item was removed. |
| Cancelled item removal | Indication that the item was not removed. |
| No items in a list | Appropriate empty-state information. |
| Item marked as Purchased | Confirmation of the updated purchase status. |
| Item changed back to Pending | Confirmation of the updated purchase status. |
| Invalid purchase status | Identification of the unsupported status. |
| Shopping list status changed | Display of the updated overall status. |
| No purchased or remaining items available | Appropriate summary state. |
| Price information unavailable | Appropriate indication that the price has not been recorded. |
| Invalid actual purchase price | Identification of the applicable validation issue. |
| Failed status recalculation | Appropriate feedback without displaying a falsely successful result. |
| Duplicate expense creation attempt | Prevention of the duplicate financial record. |
| Shopping-to-expense relationship unavailable | Appropriate feedback without creating an invalid relationship. |
| Failed operation | Appropriate feedback without falsely reporting success. |

Exact user-facing message wording must be finalized during UI and detailed feature design.

---

### 3.7.16 Unresolved Business Rule – Shopping List Without Items

The approved shopping list status rules define Pending, In Progress, and Completed based on item purchase statuses.

However, the expected status of a shopping list containing zero items has not yet been explicitly approved.

**Recommended behavior for review:**

- A shopping list without items should remain Pending.
- It should not become Completed simply because there are no remaining items.
- Once items are added, its status should be recalculated using the approved item-based rules.

**Status:** Pending product decision.

The acceptance criteria intentionally avoid treating the recommended zero-item behavior as an approved business rule.

### 3.7.17 Section Summary

This section defines detailed acceptance criteria for all 12 Shopping Management user stories.

The criteria cover shopping list management, list categories, item management, quantity and price information, purchase status tracking, automatic list status calculation, shopping progress, purchase summaries, and consistency with Money Management.

**Acceptance Criteria Count:** 62

**User Stories Covered:** 12

**Priority Distribution:**
- Must Have: 12 user stories.
- Should Have: 0 user stories.
- Could Have: 0 user stories.

**Release Scope:**
- MVP: 12 user stories.
- Future: 0 user stories.

All acceptance criteria are identified using the `AC-SHP` prefix and reference their corresponding User Story IDs.