## 3.2 Money Management

### 3.2.1 Module Overview

The Money Management module allows registered users to record, organize, update, delete, and review their personal income and expenses.

It also provides financial summaries for selected periods, including total income, total expenses, and the difference between income and expenses.

The acceptance criteria cover:

- Recording income and expenses.
- Validating transaction information and amounts.
- Assigning predefined transaction categories.
- Viewing, editing, and deleting transactions.
- Maintaining chronological transaction history.
- Organizing transactions by category.
- Calculating income and expense totals.
- Displaying the difference between income and expenses.
- Selecting daily, monthly, and custom date ranges.
- Maintaining INR as the default transaction currency.

### 3.2.2 US-MON-001 – Record Income

**User Story:** As a registered user, I want to record income so that I can maintain a record of my earnings.

**Related Requirements:** FIN-FR-001, FIN-FR-006, FIN-FR-007, FIN-FR-008

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-001 – Successfully Record Income

**Scenario:** User records income using valid information.

**Preconditions:**
- User is authenticated.
- Money Management is available.

**Acceptance Criteria:**

```gherkin
Given the user is accessing Money Management
When the user enters valid income information
And submits the transaction
Then the system validates the submitted information
And saves the income transaction successfully
And makes the transaction available in income history
```

**Expected Result:** The income transaction is saved successfully.

#### AC-MON-002 – Prevent Income Recording with Missing Required Information

**Scenario:** User submits an income transaction without required information.

**Acceptance Criteria:**

```gherkin
Given the user is recording income
When the user leaves one or more required fields empty
And attempts to save the transaction
Then the system prevents the transaction from being saved
And identifies the missing required information
```

**Expected Result:** Incomplete income transactions are rejected.

#### AC-MON-003 – Automatically Populate Income Transaction Date and Time

**Scenario:** User opens the income recording form.

**Acceptance Criteria:**

```gherkin
Given the user opens the income recording form
When the form is displayed
Then the system automatically populates the current date and time
```

**Expected Result:** Current date and time are populated by default.

#### AC-MON-004 – Allow Modification of Income Transaction Date and Time

**Scenario:** User changes the automatically populated transaction date and time.

**Acceptance Criteria:**

```gherkin
Given the income recording form contains the current date and time
When the user changes the transaction date or time
And saves the transaction using otherwise valid information
Then the system saves the transaction using the selected date and time
```

**Expected Result:** The user-selected transaction date and time are saved.

---

### 3.2.3 US-MON-002 – Assign an Income Category

**User Story:** As a registered user, I want to assign a category to an income transaction so that I can organize and review my earnings.

**Related Requirements:** FIN-FR-009, FIN-FR-010

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-005 – Display Predefined Income Categories

**Scenario:** User selects an income category.

**Acceptance Criteria:**

```gherkin
Given the user is recording or editing an income transaction
When the user accesses the income category selection
Then the system displays the approved predefined income categories
```

**Expected Result:** The available income categories include Salary, Business, Freelance, Investments, and Other.

#### AC-MON-006 – Successfully Assign an Income Category

**Scenario:** User selects a valid income category.

**Acceptance Criteria:**

```gherkin
Given the user is recording an income transaction
When the user selects an available income category
And saves the transaction using valid information
Then the system associates the selected category with the transaction
And displays the assigned category when the transaction is reviewed
```

**Expected Result:** The selected income category is correctly associated with the transaction.

#### AC-MON-007 – Prevent Invalid Income Category Assignment

**Scenario:** User submits an unsupported category value.

**Acceptance Criteria:**

```gherkin
Given the user is recording an income transaction
When an unsupported or invalid category value is submitted
Then the system rejects the invalid category
And does not save an incorrectly categorized transaction
```

**Expected Result:** Only valid supported income categories can be assigned.

---

### 3.2.4 US-MON-003 – View Income Transactions

**User Story:** As a registered user, I want to view my income transactions so that I can review my recorded earnings.

**Related Requirements:** FIN-FR-003, FIN-FR-011, FIN-FR-012, FIN-FR-013

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-008 – Successfully View Income Transactions

**Scenario:** User views recorded income transactions.

**Acceptance Criteria:**

```gherkin
Given the user has recorded income transactions
When the user opens the income transaction history
Then the system retrieves and displays the user's income transactions
And displays the available transaction information
```

**Expected Result:** The user can review their recorded income transactions.

#### AC-MON-009 – Display Income Transactions Chronologically

**Scenario:** User reviews income transaction history.

**Acceptance Criteria:**

```gherkin
Given the user has income transactions recorded on different dates
When the user views income transaction history
Then the system displays transactions in chronological order
```

**Expected Result:** Income history follows the approved chronological display order.

#### AC-MON-010 – Display an Empty State When No Income Exists

**Scenario:** User has not recorded any income transactions.

**Acceptance Criteria:**

```gherkin
Given the user has no recorded income transactions
When the user opens income transaction history
Then the system displays an appropriate empty state
And does not display fabricated transaction information
```

**Expected Result:** An appropriate empty state is displayed.

---

### 3.2.5 US-MON-004 – Edit Income Transactions

**User Story:** As a registered user, I want to edit my recorded income transactions so that I can correct or update transaction information.

**Related Requirement:** FIN-FR-004

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-011 – Successfully Update an Income Transaction

**Scenario:** User updates an existing income transaction with valid information.

**Acceptance Criteria:**

```gherkin
Given the user has an existing income transaction
When the user changes its editable information
And saves the changes using valid values
Then the system updates the existing transaction
And displays the updated transaction information
```

**Expected Result:** The existing income transaction is updated successfully.

#### AC-MON-012 – Reject Invalid Income Transaction Updates

**Scenario:** User submits invalid information while editing income.

**Acceptance Criteria:**

```gherkin
Given the user is editing an existing income transaction
When the user submits invalid or incomplete information
Then the system rejects the invalid update
And identifies the applicable validation errors
And preserves the previously saved transaction information
```

**Expected Result:** Invalid updates do not overwrite valid saved information.

#### AC-MON-013 – Handle Updates to Nonexistent Income Transactions

**Scenario:** User attempts to update a transaction that no longer exists or is unavailable.

**Acceptance Criteria:**

```gherkin
Given the requested income transaction does not exist
Or is no longer available to the user
When the user attempts to update that transaction
Then the system rejects the update
And displays appropriate feedback
```

**Expected Result:** An unavailable transaction cannot be updated.

---

### 3.2.6 US-MON-005 – Delete Income Transactions

**User Story:** As a registered user, I want to delete an income transaction so that incorrect or unwanted income records can be removed.

**Related Requirement:** FIN-FR-005

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-014 – Successfully Delete an Income Transaction

**Scenario:** User deletes an existing income transaction.

**Acceptance Criteria:**

```gherkin
Given the user has an existing income transaction
When the user confirms the deletion
Then the system deletes the selected transaction
And removes it from the active transaction history
And updates affected financial summaries
```

**Expected Result:** The selected income transaction is deleted successfully.

#### AC-MON-015 – Cancel Income Transaction Deletion

**Scenario:** User cancels the deletion operation.

**Acceptance Criteria:**

```gherkin
Given the user has selected an income transaction for deletion
When the user cancels the deletion operation
Then the system does not delete the transaction
And preserves its existing information
```

**Expected Result:** Cancelling deletion preserves the transaction.

#### AC-MON-016 – Handle Deletion of an Unavailable Income Transaction

**Scenario:** User attempts to delete a nonexistent or inaccessible transaction.

**Acceptance Criteria:**

```gherkin
Given the requested income transaction is unavailable
When the user attempts to delete it
Then the system handles the request appropriately
And does not falsely report successful deletion
```

**Expected Result:** The system communicates the unsuccessful deletion operation.

---

### 3.2.7 US-MON-006 – Record Expenses

**User Story:** As a registered user, I want to record expenses so that I can track the money I spend.

**Related Requirements:** FIN-FR-002, FIN-FR-006, FIN-FR-007, FIN-FR-008

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-017 – Successfully Record an Expense

**Scenario:** User records an expense using valid information.

**Acceptance Criteria:**

```gherkin
Given the user is accessing Money Management
When the user enters valid expense information
And submits the transaction
Then the system validates the submitted information
And saves the expense transaction successfully
And makes the transaction available in expense history
```

**Expected Result:** The expense is saved successfully.

#### AC-MON-018 – Prevent Expense Recording with Missing Required Information

**Scenario:** User submits an expense without required information.

**Acceptance Criteria:**

```gherkin
Given the user is recording an expense
When the user leaves one or more required fields empty
And attempts to save the transaction
Then the system prevents the transaction from being saved
And identifies the missing required information
```

**Expected Result:** Incomplete expense transactions are rejected.

#### AC-MON-019 – Reject Zero or Negative Expense Amounts

**Scenario:** User enters a zero or negative expense amount.

**Acceptance Criteria:**

```gherkin
Given the user is recording an expense
When the user enters an amount equal to or less than zero
And attempts to save the transaction
Then the system rejects the amount
And displays appropriate validation feedback
And does not save the expense
```

**Expected Result:** Expense amounts must be greater than zero.

#### AC-MON-020 – Automatically Populate Expense Date and Time

**Scenario:** User opens the expense recording form.

**Acceptance Criteria:**

```gherkin
Given the user opens the expense recording form
When the form is displayed
Then the system automatically populates the current date and time
```

**Expected Result:** Current date and time are populated by default.

#### AC-MON-021 – Allow Modification of Expense Date and Time

**Scenario:** User changes the default expense date or time.

**Acceptance Criteria:**

```gherkin
Given the expense recording form contains the current date and time
When the user changes the transaction date or time
And saves the expense using otherwise valid information
Then the system saves the expense using the selected date and time
```

**Expected Result:** The selected expense date and time are saved correctly.

---

### 3.2.8 US-MON-007 – Assign an Expense Category

**User Story:** As a registered user, I want to assign a category to an expense transaction so that I can organize and review my spending.

**Related Requirements:** FIN-FR-009, FIN-FR-010

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-022 – Display Predefined Expense Categories

**Scenario:** User selects an expense category.

**Acceptance Criteria:**

```gherkin
Given the user is recording or editing an expense transaction
When the user accesses the expense category selection
Then the system displays the approved predefined expense categories
```

**Expected Result:** The available expense categories include Food, Transportation, Shopping, Bills & Utilities, Health, Education, Entertainment, and Other.

#### AC-MON-023 – Successfully Assign an Expense Category

**Scenario:** User assigns a valid category to an expense.

**Acceptance Criteria:**

```gherkin
Given the user is recording an expense transaction
When the user selects an available expense category
And saves the transaction using valid information
Then the system associates the selected category with the expense
And displays the assigned category when the transaction is reviewed
```

**Expected Result:** The selected expense category is saved correctly.

#### AC-MON-024 – Reject Invalid Expense Category Assignment

**Scenario:** User submits an unsupported expense category.

**Acceptance Criteria:**

```gherkin
Given the user is recording an expense transaction
When an unsupported category value is submitted
Then the system rejects the invalid category
And does not save an incorrectly categorized transaction
```

**Expected Result:** Only valid supported expense categories can be assigned.

---

### 3.2.9 US-MON-008 – View Expense Transactions

**User Story:** As a registered user, I want to view my expense transactions so that I can review my spending history.

**Related Requirements:** FIN-FR-003, FIN-FR-011, FIN-FR-012, FIN-FR-013

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-025 – Successfully View Expense Transactions

**Scenario:** User views recorded expenses.

**Acceptance Criteria:**

```gherkin
Given the user has recorded expense transactions
When the user opens expense transaction history
Then the system retrieves and displays the user's expense transactions
And displays the available transaction information
```

**Expected Result:** The user can review their recorded expenses.

#### AC-MON-026 – Display Expense Transactions Chronologically

**Scenario:** User reviews expense transaction history.

**Acceptance Criteria:**

```gherkin
Given the user has expense transactions recorded on different dates
When the user views expense transaction history
Then the system displays transactions in chronological order
```

**Expected Result:** Expense history follows the approved chronological display order.

#### AC-MON-027 – Display an Empty State When No Expenses Exist

**Scenario:** User has not recorded any expenses.

**Acceptance Criteria:**

```gherkin
Given the user has no recorded expense transactions
When the user opens expense transaction history
Then the system displays an appropriate empty state
And does not display fabricated transaction information
```

**Expected Result:** An appropriate empty state is displayed.

---

### 3.2.10 US-MON-009 – Edit Expense Transactions

**User Story:** As a registered user, I want to edit my recorded expense transactions so that I can correct or update spending information.

**Related Requirement:** FIN-FR-004

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-028 – Successfully Update an Expense Transaction

**Scenario:** User updates an existing expense using valid information.

**Acceptance Criteria:**

```gherkin
Given the user has an existing expense transaction
When the user changes its editable information
And saves the changes using valid values
Then the system updates the existing expense
And displays the updated transaction information
```

**Expected Result:** The existing expense is updated successfully.

#### AC-MON-029 – Reject Invalid Expense Transaction Updates

**Scenario:** User submits invalid information while editing an expense.

**Acceptance Criteria:**

```gherkin
Given the user is editing an existing expense transaction
When the user submits invalid or incomplete information
Then the system rejects the invalid update
And identifies the applicable validation errors
And preserves the previously saved transaction information
```

**Expected Result:** Invalid expense updates do not overwrite valid saved information.

#### AC-MON-030 – Handle Updates to Unavailable Expense Transactions

**Scenario:** User attempts to update a nonexistent or inaccessible expense.

**Acceptance Criteria:**

```gherkin
Given the requested expense transaction is unavailable
When the user attempts to update it
Then the system rejects the update
And displays appropriate feedback
```

**Expected Result:** An unavailable expense cannot be updated.

---

### 3.2.11 US-MON-010 – Delete Expense Transactions

**User Story:** As a registered user, I want to delete an expense transaction so that incorrect or unwanted expense records can be removed.

**Related Requirement:** FIN-FR-005

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-031 – Successfully Delete an Expense Transaction

**Scenario:** User deletes an existing expense.

**Acceptance Criteria:**

```gherkin
Given the user has an existing expense transaction
When the user confirms the deletion
Then the system deletes the selected expense
And removes it from active expense history
And updates affected financial summaries
```

**Expected Result:** The expense is deleted successfully.

#### AC-MON-032 – Cancel Expense Transaction Deletion

**Scenario:** User cancels an expense deletion operation.

**Acceptance Criteria:**

```gherkin
Given the user has selected an expense for deletion
When the user cancels the deletion operation
Then the system does not delete the expense
And preserves its existing information
```

**Expected Result:** Cancelling deletion preserves the expense.

#### AC-MON-033 – Handle Deletion of an Unavailable Expense

**Scenario:** User attempts to delete an unavailable expense.

**Acceptance Criteria:**

```gherkin
Given the requested expense transaction is unavailable
When the user attempts to delete it
Then the system handles the request appropriately
And does not falsely report successful deletion
```

**Expected Result:** The unsuccessful deletion operation is communicated appropriately.

---

### 3.2.12 US-MON-011 – View All Income and Expense Transactions Together

**User Story:** As a registered user, I want to view income and expense transactions together so that I can review my overall financial activity in one place.

**Related Requirements:** FIN-FR-003, FIN-FR-012, FIN-FR-013

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-034 – Successfully View Combined Transaction History

**Scenario:** User views both income and expenses together.

**Acceptance Criteria:**

```gherkin
Given the user has recorded income and expense transactions
When the user opens the combined transaction history
Then the system displays both income and expense transactions
And identifies the transaction type correctly
```

**Expected Result:** Income and expenses are available together in a combined history.

#### AC-MON-035 – Display Combined Transactions Chronologically

**Scenario:** User reviews combined transaction history.

**Acceptance Criteria:**

```gherkin
Given the user has income and expense transactions from different dates
When the user views combined transaction history
Then the system displays the transactions in chronological order
And maintains their correct transaction types
```

**Expected Result:** Both transaction types follow the approved chronological display order.

#### AC-MON-036 – Display Combined Transaction Empty State

**Scenario:** User has no recorded income or expenses.

**Acceptance Criteria:**

```gherkin
Given the user has no recorded financial transactions
When the user opens combined transaction history
Then the system displays an appropriate empty state
And does not display fabricated transaction information
```

**Expected Result:** An appropriate empty state is displayed.

---

### 3.2.13 US-MON-012 – Organize and Review Transactions by Category

**User Story:** As a registered user, I want to organize and review transactions by category so that I can understand how my income and expenses are distributed.

**Related Requirements:** FIN-FR-011, FIN-FR-012, FIN-FR-013

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-037 – Review Transactions by Category

**Scenario:** User reviews transactions associated with a selected category.

**Acceptance Criteria:**

```gherkin
Given the user has transactions assigned to different categories
When the user selects an available category
Then the system displays the transactions associated with that category
And excludes transactions assigned to unrelated categories
```

**Expected Result:** Transactions are correctly organized and displayed by category.

#### AC-MON-038 – Review Categories with No Transactions

**Scenario:** User selects a category without recorded transactions.

**Acceptance Criteria:**

```gherkin
Given the selected category has no associated transactions
When the user views that category
Then the system displays an appropriate empty state
```

**Expected Result:** The system does not display transactions belonging to other categories.

#### AC-MON-039 – Maintain Correct Category Associations After Transaction Updates

**Scenario:** User changes a transaction's category.

**Acceptance Criteria:**

```gherkin
Given the user has an existing categorized transaction
When the user updates its category using a valid category
And saves the changes
Then the system associates the transaction with the updated category
And displays it under the correct category
```

**Expected Result:** Updated category associations remain consistent.

---

### 3.2.14 US-MON-013 – View Total Income for a Selected Period

**User Story:** As a registered user, I want to view total income for a selected period so that I can understand how much money I earned during that period.

**Related Requirements:** FIN-FR-014, FIN-FR-017, FIN-FR-018

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-040 – Calculate Total Income for a Selected Period

**Scenario:** User views total income for a period containing income transactions.

**Acceptance Criteria:**

```gherkin
Given the user has income transactions within the selected period
When the user requests the income summary
Then the system calculates the total using income transactions within that period
And displays the calculated total income
```

**Expected Result:** Total income equals the sum of eligible income transactions within the selected period.

#### AC-MON-041 – Exclude Transactions Outside the Selected Period

**Scenario:** User selects a period that excludes some income transactions.

**Acceptance Criteria:**

```gherkin
Given the user has income transactions inside and outside the selected period
When the user requests the income summary
Then the system includes only transactions within the selected period
And excludes transactions outside the selected period
```

**Expected Result:** Income summaries use only the selected period's transactions.

#### AC-MON-042 – Display Zero Total When No Income Exists in the Selected Period

**Scenario:** No income transactions exist within the selected period.

**Acceptance Criteria:**

```gherkin
Given the user has no income transactions within the selected period
When the user requests the income summary
Then the system displays a zero income total
And does not include transactions from outside the selected period
```

**Expected Result:** The income total is zero when no eligible income transactions exist.

---

### 3.2.15 US-MON-014 – View Total Expenses for a Selected Period

**User Story:** As a registered user, I want to view total expenses for a selected period so that I can understand how much money I spent during that period.

**Related Requirements:** FIN-FR-015, FIN-FR-017, FIN-FR-018

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-043 – Calculate Total Expenses for a Selected Period

**Scenario:** User views total expenses for a period containing expense transactions.

**Acceptance Criteria:**

```gherkin
Given the user has expense transactions within the selected period
When the user requests the expense summary
Then the system calculates the total using expense transactions within that period
And displays the calculated total expenses
```

**Expected Result:** Total expenses equal the sum of eligible expense transactions within the selected period.

#### AC-MON-044 – Exclude Expenses Outside the Selected Period

**Scenario:** User selects a period that excludes some expenses.

**Acceptance Criteria:**

```gherkin
Given the user has expense transactions inside and outside the selected period
When the user requests the expense summary
Then the system includes only transactions within the selected period
And excludes transactions outside the selected period
```

**Expected Result:** Expense summaries use only the selected period's transactions.

#### AC-MON-045 – Display Zero Total When No Expenses Exist in the Selected Period

**Scenario:** No expense transactions exist within the selected period.

**Acceptance Criteria:**

```gherkin
Given the user has no expense transactions within the selected period
When the user requests the expense summary
Then the system displays a zero expense total
And does not include expenses from outside the selected period
```

**Expected Result:** The expense total is zero when no eligible expense transactions exist.

---

### 3.2.16 US-MON-015 – View the Difference Between Income and Expenses

**User Story:** As a registered user, I want to view the difference between income and expenses for a selected period so that I can understand my financial position during that period.

**Related Requirements:** FIN-FR-016, FIN-FR-017, FIN-FR-018

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-046 – Calculate the Difference Between Income and Expenses

**Scenario:** User views the financial difference for a selected period.

**Acceptance Criteria:**

```gherkin
Given the user has income and expense transactions within the selected period
When the user requests the financial difference
Then the system calculates total income minus total expenses
And displays the resulting difference
```

**Expected Result:** Financial difference is calculated using:

`Financial Difference = Total Income - Total Expenses`

#### AC-MON-047 – Calculate a Positive Financial Difference

**Scenario:** Income is greater than expenses.

**Acceptance Criteria:**

```gherkin
Given total income is greater than total expenses
When the system calculates the financial difference
Then the system displays the positive difference
```

**Expected Result:** The resulting difference is greater than zero.

#### AC-MON-048 – Calculate a Negative Financial Difference

**Scenario:** Expenses are greater than income.

**Acceptance Criteria:**

```gherkin
Given total expenses are greater than total income
When the system calculates the financial difference
Then the system displays the negative difference
```

**Expected Result:** The resulting difference is less than zero.

#### AC-MON-049 – Calculate a Zero Financial Difference

**Scenario:** Income and expenses are equal.

**Acceptance Criteria:**

```gherkin
Given total income equals total expenses
When the system calculates the financial difference
Then the system displays a zero difference
```

**Expected Result:** The resulting financial difference is zero.

#### AC-MON-050 – Calculate Financial Difference When One Transaction Type Is Missing

**Scenario:** The selected period contains only income or only expenses.

**Acceptance Criteria:**

```gherkin
Given the selected period contains only income or only expense transactions
When the system calculates the financial difference
Then the system treats the missing transaction type as zero
And calculates the difference using the available transactions
```

**Expected Result:** The financial difference is calculated correctly even when one transaction type has no records.

---

### 3.2.17 US-MON-016 – Select a Period for Financial Summaries

**User Story:** As a registered user, I want to select a period for financial summaries so that I can review income and expenses over different time ranges.

**Related Requirements:** FIN-FR-017, FIN-FR-018

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-051 – Select a Daily Financial Summary

**Scenario:** User selects a daily summary.

**Acceptance Criteria:**

```gherkin
Given the user is viewing financial summaries
When the user selects a daily summary
Then the system calculates the financial summary using transactions
within the selected day
```

**Expected Result:** Only transactions belonging to the selected day are included.

#### AC-MON-052 – Select a Monthly Financial Summary

**Scenario:** User selects a monthly summary.

**Acceptance Criteria:**

```gherkin
Given the user is viewing financial summaries
When the user selects a month
Then the system calculates the financial summary using transactions
within the selected month
```

**Expected Result:** Only transactions belonging to the selected month are included.

#### AC-MON-053 – Select a Custom Date Range

**Scenario:** User selects a custom date range.

**Acceptance Criteria:**

```gherkin
Given the user is viewing financial summaries
When the user selects a valid custom start date and end date
Then the system calculates the financial summary
using transactions within the selected date range
```

**Expected Result:** The summary reflects the selected custom date range.

#### AC-MON-054 – Reject an Invalid Custom Date Range

**Scenario:** User selects an invalid date range.

**Acceptance Criteria:**

```gherkin
Given the user is selecting a custom financial summary period
When the user selects a start date later than the end date
Then the system rejects the invalid date range
And displays appropriate validation feedback
And does not calculate a misleading summary
```

**Expected Result:** Invalid custom date ranges are rejected.

#### AC-MON-055 – Update Financial Summary When the Selected Period Changes

**Scenario:** User changes the financial summary period.

**Acceptance Criteria:**

```gherkin
Given the user is viewing a financial summary for one period
When the user selects another valid period
Then the system recalculates the financial summary
And displays information for the newly selected period
```

**Expected Result:** Financial summaries reflect the currently selected period.

---

### 3.2.18 US-MON-017 – Record and Display Transactions Using the Default INR Currency

**User Story:** As a registered user, I want transactions to use Indian Rupees (INR) as the default currency so that my financial records and summaries are displayed consistently.

**Related Requirement:** FIN-FR-019

**Priority:** Must Have

**Release Scope:** MVP

#### AC-MON-056 – Use INR as the Default Transaction Currency

**Scenario:** User records a new financial transaction.

**Acceptance Criteria:**

```gherkin
Given the user is recording an income or expense transaction
When the transaction form is displayed
Then the system uses INR as the default transaction currency
```

**Expected Result:** New MVP transactions use INR by default.

#### AC-MON-057 – Display Transactions Using INR

**Scenario:** User views saved financial transactions.

**Acceptance Criteria:**

```gherkin
Given the user has saved income and expense transactions
When the user views transaction history or financial summaries
Then the system displays transaction amounts using INR
And maintains consistent currency representation
```

**Expected Result:** Transaction history and financial summaries use INR consistently.

#### AC-MON-058 – Maintain INR Consistency in Financial Calculations

**Scenario:** System calculates financial summaries.

**Acceptance Criteria:**

```gherkin
Given the user has recorded income and expense transactions in INR
When the system calculates financial summaries
Then the system performs the calculations using the recorded INR amounts
And displays the resulting values using INR
```

**Expected Result:** Financial calculations maintain consistent INR currency representation.

---

### 3.2.19 Module-Level Business and Validation Rules

The following rules apply to the Money Management module:

1. Income and expense amounts must be greater than zero.
2. Required transaction information must be provided before saving.
3. Current date and time must be populated automatically when recording a transaction.
4. Users must be able to modify the transaction date and time before saving.
5. Income transactions must use the approved predefined income categories:
   - Salary
   - Business
   - Freelance
   - Investments
   - Other
6. Expense transactions must use the approved predefined expense categories:
   - Food
   - Transportation
   - Shopping
   - Bills & Utilities
   - Health
   - Education
   - Entertainment
   - Other
7. Transactions must maintain their correct income or expense type.
8. Transaction history must follow the approved chronological display order.
9. Financial summaries must include only transactions within the selected period.
10. Daily, monthly, and custom date-range summaries must be supported.
11. Financial difference must be calculated as total income minus total expenses.
12. A missing income or expense total must be treated as zero when calculating the financial difference.
13. All MVP transactions must use INR as the default currency.
14. Deleting or updating a transaction must result in accurate affected financial summaries.
15. Invalid or unsuccessful operations must not falsely report successful completion.
16. A failed update or deletion must not incorrectly modify existing transaction information.

### 3.2.20 Error and Feedback Requirements

The following table defines the expected meaning of feedback for relevant Money Management operations.

| Scenario | Expected Feedback |
|---|---|
| Successful income recording | Confirmation that income was saved successfully. |
| Successful expense recording | Confirmation that the expense was saved successfully. |
| Missing required information | Identification of missing transaction information. |
| Zero or negative amount | Notification that the transaction amount must be greater than zero. |
| Invalid transaction information | Identification of applicable validation errors. |
| Invalid category | Notification that the selected category is not supported. |
| Successful transaction update | Confirmation that transaction information was updated. |
| Failed transaction update | Notification that the transaction could not be updated. |
| Successful transaction deletion | Confirmation that the transaction was deleted. |
| Cancelled deletion | Indication that the transaction was not deleted. |
| Unavailable transaction | Notification that the requested transaction cannot be found or accessed. |
| No transaction history | Appropriate empty-state information. |
| No income in selected period | Display of zero total income. |
| No expenses in selected period | Display of zero total expenses. |
| Invalid custom date range | Notification that the selected date range is invalid. |
| Financial summary unavailable | Appropriate feedback that the summary could not be retrieved or calculated. |
| Successful transaction save | Display of the saved amount using INR. |

Exact user-facing message wording must be finalized during UI and detailed feature design.

### 3.2.21 Section Summary

This section defines detailed acceptance criteria for all 17 Money Management user stories.

The criteria cover income and expense recording, category assignment, transaction history, transaction updates and deletion, financial summaries, period selection, and INR currency handling.

**Acceptance Criteria Count:** 58

**User Stories Covered:** 17

**Priority Distribution:**
- Must Have: 17 user stories.
- Should Have: 0 user stories.
- Could Have: 0 user stories.

**Release Scope:**
- MVP: 17 user stories.
- Future: 0 user stories.

All acceptance criteria are identified using the `AC-MON` prefix and reference their corresponding User Story IDs.