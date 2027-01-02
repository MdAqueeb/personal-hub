# 4.2 Money Management

## 4.2.1 Overview

The Money Management module allows registered users to record, organize, manage, and review their personal income and expenses.

It provides transaction history and financial summaries to help users understand their financial activities over selected periods.

### Feature Groups

1. Income Management
2. Expense Management
3. Transaction Management
4. Financial Summary & Tracking
5. Currency Management

---

## 4.2.2 Income Management

### US-MON-001: Record Income

| Field | Details |
|---|---|
| User Story ID | US-MON-001 |
| Title | Record Income |
| Module | Money Management |
| Related Requirements | FIN-FR-001, FIN-FR-006, FIN-FR-007, FIN-FR-008 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Authenticated user |

**User Story**

As a registered user,  
I want to record my income transactions,  
So that I can maintain a record of the money I receive.

**Acceptance Criteria**

```gherkin id="mon001"
Scenario: Successfully record income
Given the user is authenticated
And the user is on the income entry interface
When the user enters a valid income amount
And provides the required transaction information
And saves the transaction
Then the system shall validate the information
And save the income transaction
And display the saved transaction

Scenario: Record income with an invalid amount
Given the user is entering an income transaction
When the user enters an amount that is zero or negative
And attempts to save the transaction
Then the system shall reject the transaction
And display an appropriate validation message

Scenario: Record income with missing required information
Given the user is entering an income transaction
When the user submits the transaction without required information
Then the system shall prevent saving the transaction
And display appropriate validation messages

Scenario: Default transaction date and time
Given the user opens the income entry interface
When the transaction form is displayed
Then the system shall populate the current date and time by default

Scenario: Change transaction date and time
Given the user is entering an income transaction
When the user changes the default transaction date or time
And saves the transaction with valid information
Then the system shall save the selected date and time
```

### US-MON-002: Assign an Income Category

| Field | Details |
|---|---|
| User Story ID | US-MON-002 |
| Title | Assign an Income Category |
| Module | Money Management |
| Related Requirements | FIN-FR-009, FIN-FR-010 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-001 |

**User Story**

As a registered user,  
I want to assign an appropriate category to my income transaction,  
So that I can organize and understand the different sources of my income.

**Acceptance Criteria**

```gherkin id="mon002"
Scenario: Select a predefined income category
Given the user is recording an income transaction
When the user opens the income category selector
Then the system shall display the predefined income categories
Including Salary, Business, Freelance, Investments, and Other

Scenario: Assign a category to income
Given the user is recording an income transaction
When the user selects an appropriate income category
And saves the transaction
Then the system shall save the selected category with the transaction

Scenario: Change an income category
Given the user is editing an income transaction
When the user selects a different income category
And saves the changes
Then the system shall update the transaction category
```

### US-MON-003: View Income Transactions

| Field | Details |
|---|---|
| User Story ID | US-MON-003 |
| Title | View Income Transactions |
| Module | Money Management |
| Related Requirements | FIN-FR-003, FIN-FR-011, FIN-FR-012, FIN-FR-013 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-001 |

**User Story**

As a registered user,  
I want to view my recorded income transactions,  
So that I can review the money I have received.

**Acceptance Criteria**

```gherkin id="mon003"
Scenario: View recorded income transactions
Given the user is authenticated
And income transactions have been recorded
When the user opens the income transaction history
Then the system shall display the user's income transactions
And display their relevant transaction information

Scenario: View income transactions chronologically
Given the user has multiple income transactions
When the user views the income transaction history
Then the system shall organize the transactions chronologically

Scenario: No income transactions are available
Given the user has not recorded any income transactions
When the user opens the income transaction history
Then the system shall display an appropriate empty state
```

### US-MON-004: Edit Income Transactions

| Field | Details |
|---|---|
| User Story ID | US-MON-004 |
| Title | Edit Income Transactions |
| Module | Money Management |
| Related Requirements | FIN-FR-004 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-001 |

**User Story**

As a registered user,  
I want to edit my recorded income transactions,  
So that I can correct or update inaccurate transaction information.

**Acceptance Criteria**

```gherkin id="mon004"
Scenario: Successfully edit an income transaction
Given the user has an existing income transaction
When the user updates the transaction information
And saves the changes
Then the system shall validate the updated information
And save the changes
And display the updated transaction

Scenario: Edit income using an invalid amount
Given the user is editing an income transaction
When the user enters a zero or negative amount
And attempts to save the changes
Then the system shall reject the update
And display an appropriate validation message

Scenario: Cancel income transaction editing
Given the user is editing an income transaction
When the user cancels the changes without saving
Then the system shall preserve the previously saved transaction information
```

### US-MON-005: Delete Income Transactions

| Field | Details |
|---|---|
| User Story ID | US-MON-005 |
| Title | Delete Income Transactions |
| Module | Money Management |
| Related Requirements | FIN-FR-005 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-001 |

**User Story**

As a registered user,  
I want to delete an income transaction,  
So that I can remove incorrect or unwanted income records.

**Acceptance Criteria**

```gherkin id="mon005"
Scenario: Successfully delete an income transaction
Given the user has an existing income transaction
When the user selects the delete option
And confirms the deletion if confirmation is requested
Then the system shall delete the selected transaction
And remove it from the income transaction history

Scenario: Cancel income transaction deletion
Given the user has selected an income transaction for deletion
And a deletion confirmation is displayed
When the user cancels the deletion
Then the system shall retain the income transaction

Scenario: Attempt to access a deleted income transaction
Given an income transaction has been deleted
When the user views the income transaction history
Then the system shall not display the deleted transaction
```

---

## 4.2.3 Expense Management

### US-MON-006: Record Expenses

| Field | Details |
|---|---|
| User Story ID | US-MON-006 |
| Title | Record Expenses |
| Module | Money Management |
| Related Requirements | FIN-FR-002, FIN-FR-006, FIN-FR-007, FIN-FR-008 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Authenticated user |

**User Story**

As a registered user,  
I want to record my expenses,  
So that I can maintain a record of the money I spend.

**Acceptance Criteria**

```gherkin id="mon006"
Scenario: Successfully record an expense
Given the user is authenticated
And the user is on the expense entry interface
When the user enters a valid expense amount
And provides the required transaction information
And saves the transaction
Then the system shall validate the information
And save the expense transaction
And display the saved transaction

Scenario: Record an expense with an invalid amount
Given the user is entering an expense transaction
When the user enters an amount that is zero or negative
And attempts to save the transaction
Then the system shall reject the transaction
And display an appropriate validation message

Scenario: Record an expense with missing required information
Given the user is entering an expense transaction
When the user submits the transaction without required information
Then the system shall prevent saving the transaction
And display appropriate validation messages

Scenario: Default expense date and time
Given the user opens the expense entry interface
When the transaction form is displayed
Then the system shall populate the current date and time by default

Scenario: Change expense date and time
Given the user is entering an expense transaction
When the user changes the default transaction date or time
And saves the transaction with valid information
Then the system shall save the selected date and time
```

### US-MON-007: Assign an Expense Category

| Field | Details |
|---|---|
| User Story ID | US-MON-007 |
| Title | Assign an Expense Category |
| Module | Money Management |
| Related Requirements | FIN-FR-009, FIN-FR-010 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-006 |

**User Story**

As a registered user,  
I want to assign an appropriate category to my expense transaction,  
So that I can organize and understand where my money is being spent.

**Acceptance Criteria**

```gherkin id="mon007"
Scenario: Select a predefined expense category
Given the user is recording an expense transaction
When the user opens the expense category selector
Then the system shall display the predefined expense categories
Including Food, Transportation, Shopping, Bills & Utilities, Health, Education, Entertainment, and Other

Scenario: Assign a category to an expense
Given the user is recording an expense transaction
When the user selects an appropriate expense category
And saves the transaction
Then the system shall save the selected category with the transaction

Scenario: Change an expense category
Given the user is editing an expense transaction
When the user selects a different expense category
And saves the changes
Then the system shall update the transaction category
```

### US-MON-008: View Expense Transactions

| Field | Details |
|---|---|
| User Story ID | US-MON-008 |
| Title | View Expense Transactions |
| Module | Money Management |
| Related Requirements | FIN-FR-003, FIN-FR-011, FIN-FR-012, FIN-FR-013 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-006 |

**User Story**

As a registered user,  
I want to view my recorded expense transactions,  
So that I can review where and when I have spent money.

**Acceptance Criteria**

```gherkin id="mon008"
Scenario: View recorded expense transactions
Given the user is authenticated
And expense transactions have been recorded
When the user opens the expense transaction history
Then the system shall display the user's expense transactions
And display their relevant transaction information

Scenario: View expense transactions chronologically
Given the user has multiple expense transactions
When the user views the expense transaction history
Then the system shall organize the transactions chronologically

Scenario: No expense transactions are available
Given the user has not recorded any expense transactions
When the user opens the expense transaction history
Then the system shall display an appropriate empty state
```

### US-MON-009: Edit Expense Transactions

| Field | Details |
|---|---|
| User Story ID | US-MON-009 |
| Title | Edit Expense Transactions |
| Module | Money Management |
| Related Requirements | FIN-FR-004 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-006 |

**User Story**

As a registered user,  
I want to edit my recorded expense transactions,  
So that I can correct or update inaccurate expense information.

**Acceptance Criteria**

```gherkin id="mon009"
Scenario: Successfully edit an expense transaction
Given the user has an existing expense transaction
When the user updates the transaction information
And saves the changes
Then the system shall validate the updated information
And save the changes
And display the updated transaction

Scenario: Edit expense using an invalid amount
Given the user is editing an expense transaction
When the user enters a zero or negative amount
And attempts to save the changes
Then the system shall reject the update
And display an appropriate validation message

Scenario: Cancel expense transaction editing
Given the user is editing an expense transaction
When the user cancels the changes without saving
Then the system shall preserve the previously saved transaction information
```

### US-MON-010: Delete Expense Transactions

| Field | Details |
|---|---|
| User Story ID | US-MON-010 |
| Title | Delete Expense Transactions |
| Module | Money Management |
| Related Requirements | FIN-FR-005 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-006 |

**User Story**

As a registered user,  
I want to delete an expense transaction,  
So that I can remove incorrect or unwanted expense records.

**Acceptance Criteria**

```gherkin id="mon010"
Scenario: Successfully delete an expense transaction
Given the user has an existing expense transaction
When the user selects the delete option
And confirms the deletion if confirmation is requested
Then the system shall delete the selected transaction
And remove it from the expense transaction history

Scenario: Cancel expense transaction deletion
Given the user has selected an expense transaction for deletion
And a deletion confirmation is displayed
When the user cancels the deletion
Then the system shall retain the expense transaction

Scenario: Attempt to access a deleted expense transaction
Given an expense transaction has been deleted
When the user views the expense transaction history
Then the system shall not display the deleted transaction
```

---

## 4.2.4 Transaction Management

### US-MON-011: View All Income and Expense Transactions Together

| Field | Details |
|---|---|
| User Story ID | US-MON-011 |
| Title | View All Income and Expense Transactions Together |
| Module | Money Management |
| Related Requirements | FIN-FR-003, FIN-FR-012, FIN-FR-013 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-003, US-MON-008 |

**User Story**

As a registered user,  
I want to view my income and expense transactions together,  
So that I can review my overall financial activity in one place.

**Acceptance Criteria**

```gherkin id="mon011"
Scenario: View combined transaction history
Given the user has recorded income and expense transactions
When the user opens the combined transaction history
Then the system shall display both income and expense transactions
And identify each transaction by its type
And organize the transactions chronologically

Scenario: View combined history containing only income
Given the user has recorded income transactions
And no expense transactions are available
When the user opens the combined transaction history
Then the system shall display the available income transactions

Scenario: View combined history containing only expenses
Given the user has recorded expense transactions
And no income transactions are available
When the user opens the combined transaction history
Then the system shall display the available expense transactions

Scenario: No transactions are available
Given the user has not recorded any transactions
When the user opens the combined transaction history
Then the system shall display an appropriate empty state
```

### US-MON-012: Organize and Review Transactions by Category

| Field | Details |
|---|---|
| User Story ID | US-MON-012 |
| Title | Organize and Review Transactions by Category |
| Module | Money Management |
| Related Requirements | FIN-FR-011, FIN-FR-012, FIN-FR-013 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-002, US-MON-007 |

**User Story**

As a registered user,  
I want to organize and review my transactions by category,  
So that I can understand the different categories of my income and expenses.

**Acceptance Criteria**

```gherkin id="mon012"
Scenario: View transactions belonging to a selected category
Given the user has transactions assigned to different categories
When the user selects a category
Then the system shall display transactions belonging to the selected category

Scenario: Review income and expense categories
Given the user has recorded income and expense transactions
When the user reviews transaction categories
Then the system shall maintain the appropriate income and expense category associations

Scenario: Selected category has no transactions
Given a category has no associated transactions
When the user selects that category
Then the system shall display an appropriate empty state
```

---

## 4.2.5 Financial Summary & Tracking

### US-MON-013: View Total Income for a Selected Period

| Field | Details |
|---|---|
| User Story ID | US-MON-013 |
| Title | View Total Income for a Selected Period |
| Module | Money Management |
| Related Requirements | FIN-FR-014, FIN-FR-017, FIN-FR-018 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-001 |

**User Story**

As a registered user,  
I want to view my total income for a selected period,  
So that I can understand how much money I received during that period.

**Acceptance Criteria**

```gherkin id="mon013"
Scenario: View total income for a selected period
Given the user has recorded income transactions
And a valid date range is selected
When the user views the financial summary
Then the system shall calculate the total income
Using only income transactions within the selected period
And display the calculated amount

Scenario: No income exists within the selected period
Given the user has no income transactions within the selected period
When the user views the income summary
Then the system shall display zero total income

Scenario: Income transactions exist outside the selected period
Given the user has income transactions inside and outside the selected period
When the user views the income summary
Then the system shall include only transactions within the selected period
```

### US-MON-014: View Total Expenses for a Selected Period

| Field | Details |
|---|---|
| User Story ID | US-MON-014 |
| Title | View Total Expenses for a Selected Period |
| Module | Money Management |
| Related Requirements | FIN-FR-015, FIN-FR-017, FIN-FR-018 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-006 |

**User Story**

As a registered user,  
I want to view my total expenses for a selected period,  
So that I can understand how much money I spent during that period.

**Acceptance Criteria**

```gherkin id="mon014"
Scenario: View total expenses for a selected period
Given the user has recorded expense transactions
And a valid date range is selected
When the user views the financial summary
Then the system shall calculate the total expenses
Using only expense transactions within the selected period
And display the calculated amount

Scenario: No expenses exist within the selected period
Given the user has no expense transactions within the selected period
When the user views the expense summary
Then the system shall display zero total expenses

Scenario: Expense transactions exist outside the selected period
Given the user has expense transactions inside and outside the selected period
When the user views the expense summary
Then the system shall include only transactions within the selected period
```

### US-MON-015: View the Difference Between Income and Expenses

| Field | Details |
|---|---|
| User Story ID | US-MON-015 |
| Title | View the Difference Between Income and Expenses |
| Module | Money Management |
| Related Requirements | FIN-FR-016, FIN-FR-017, FIN-FR-018 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-013, US-MON-014 |

**User Story**

As a registered user,  
I want to view the difference between my total income and expenses,  
So that I can understand my financial position for a selected period.

**Acceptance Criteria**

```gherkin id="mon015"
Scenario: Calculate a positive financial difference
Given the user has income and expense transactions within the selected period
And total income is greater than total expenses
When the user views the financial summary
Then the system shall calculate the difference
As total income minus total expenses
And display the positive result

Scenario: Calculate a negative financial difference
Given the user has income and expense transactions within the selected period
And total expenses are greater than total income
When the user views the financial summary
Then the system shall calculate the difference
As total income minus total expenses
And display the negative result

Scenario: Calculate a zero financial difference
Given total income and total expenses are equal within the selected period
When the user views the financial summary
Then the system shall display a zero financial difference

Scenario: No transactions exist within the selected period
Given no income or expense transactions exist within the selected period
When the user views the financial summary
Then the system shall display zero income
And zero expenses
And a zero financial difference
```

### US-MON-016: Select a Period for Financial Summaries

| Field | Details |
|---|---|
| User Story ID | US-MON-016 |
| Title | Select a Period for Financial Summaries |
| Module | Money Management |
| Related Requirements | FIN-FR-017, FIN-FR-018 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-013, US-MON-014, US-MON-015 |

**User Story**

As a registered user,  
I want to select a period for my financial summaries,  
So that I can review my income and expenses over different time periods.

**Acceptance Criteria**

```gherkin id="mon016"
Scenario: View a daily financial summary
Given the user is viewing the financial summary
When the user selects a daily period
Then the system shall calculate and display the summary for the selected day

Scenario: View a monthly financial summary
Given the user is viewing the financial summary
When the user selects a monthly period
Then the system shall calculate and display the summary for the selected month

Scenario: View a custom date-range financial summary
Given the user is viewing the financial summary
When the user selects a valid custom start date and end date
Then the system shall calculate and display the summary for the selected date range

Scenario: Select an invalid custom date range
Given the user is selecting a custom date range
When the user selects an end date earlier than the start date
Then the system shall reject the invalid date range
And display an appropriate validation message
```

---

## 4.2.6 Currency Management

### US-MON-017: Record and Display Transactions Using the Default INR Currency

| Field | Details |
|---|---|
| User Story ID | US-MON-017 |
| Title | Record and Display Transactions Using the Default INR Currency |
| Module | Money Management |
| Related Requirements | FIN-FR-019 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-MON-001, US-MON-006 |

**User Story**

As a registered user,  
I want my income and expense transactions to use Indian Rupees (INR) by default,  
So that I can manage my financial records using the application's default currency.

**Acceptance Criteria**

```gherkin id="mon017"
Scenario: Record an income transaction using INR
Given the user is recording an income transaction
When the transaction amount is entered and saved
Then the system shall store the transaction using INR as the currency

Scenario: Record an expense transaction using INR
Given the user is recording an expense transaction
When the transaction amount is entered and saved
Then the system shall store the transaction using INR as the currency

Scenario: Display financial information using INR
Given the user has recorded income and expense transactions
When the user views transaction history or financial summaries
Then the system shall display the monetary amounts using the INR currency format
```

---

## 4.2.7 User Story Summary

| User Story ID | Title | Priority | Scope |
|---|---|---|---|
| US-MON-001 | Record Income | Must Have | MVP |
| US-MON-002 | Assign an Income Category | Must Have | MVP |
| US-MON-003 | View Income Transactions | Must Have | MVP |
| US-MON-004 | Edit Income Transactions | Must Have | MVP |
| US-MON-005 | Delete Income Transactions | Must Have | MVP |
| US-MON-006 | Record Expenses | Must Have | MVP |
| US-MON-007 | Assign an Expense Category | Must Have | MVP |
| US-MON-008 | View Expense Transactions | Must Have | MVP |
| US-MON-009 | Edit Expense Transactions | Must Have | MVP |
| US-MON-010 | Delete Expense Transactions | Must Have | MVP |
| US-MON-011 | View All Income and Expense Transactions Together | Must Have | MVP |
| US-MON-012 | Organize and Review Transactions by Category | Must Have | MVP |
| US-MON-013 | View Total Income for a Selected Period | Must Have | MVP |
| US-MON-014 | View Total Expenses for a Selected Period | Must Have | MVP |
| US-MON-015 | View the Difference Between Income and Expenses | Must Have | MVP |
| US-MON-016 | Select a Period for Financial Summaries | Must Have | MVP |
| US-MON-017 | Record and Display Transactions Using the Default INR Currency | Must Have | MVP |

**Total User Stories:** 17

**Priority Distribution:**
- Must Have: 17
- Should Have: 0
- Could Have: 0

**Scope Distribution:**
- MVP: 17
- Future: 0

---

## 4.2.8 Module-Level Notes

1. Income and expenses must be maintained as separate transaction types.
2. Each transaction must have an appropriate predefined category.
3. The system must use the current date and time by default when a transaction is created, while allowing the user to change them before saving.
4. Transaction amounts must be greater than zero.
5. Transaction history must be maintained chronologically.
6. Financial summaries must include only transactions within the selected period.
7. The financial difference must be calculated as:

   **Financial Difference = Total Income − Total Expenses**

8. The default currency for MVP transactions is Indian Rupees (INR).
9. Deleting or editing transactions must be reflected in relevant financial summaries.
10. Financial records must remain private and accessible only to their authorized owner.
11. Shopping purchases may be used to initiate expense creation, but the system must obtain user confirmation before creating the expense. This integration is covered under Section 4.10.
12. Automatic bank synchronization, investment management, dedicated savings management, and advanced financial analytics are outside the MVP scope.

**End of Section 4.2 – Money Management**