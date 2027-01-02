# 1. Introduction

## 1.1 Purpose

The purpose of this document is to define user stories for PersonalHub from the perspective of its users.

It describes how different users interact with the application, what they want to accomplish, and the benefits they expect from its features.

This document translates the approved functional requirements into user-focused stories to help the development team understand user needs and expected application behavior.

It also establishes acceptance criteria and describes normal, alternative, and exceptional workflows to support implementation and testing.

## 1.2 Product Overview

PersonalHub is a Personal Life Management Platform designed to help users organize, manage, and track different aspects of their personal lives through a unified application.

The application provides interconnected modules that allow users to manage their daily activities, finances, tasks, habits, goals, personal information, shopping, and health-related records.

PersonalHub includes the following major application modules:

1. User & Account Management
2. Money Management
3. Task & Habit Management
4. Time Management
5. Notes & Personal Information
6. Goals & Planning
7. Shopping Management
8. Health & Fitness
9. Dashboard & Overview
10. Cross-Module Integration

Users can manage individual modules independently while also benefiting from relevant connections between modules.

The central dashboard provides an overview of selected modules, while each module also provides its own dedicated overview.

## 1.3 Scope of User Stories

This document covers user interactions and expected application behavior across all major PersonalHub modules.

The scope includes:

- Identifying user roles, responsibilities, and access permissions.
- Defining user stories based on user needs and expected outcomes.
- Documenting functional interactions within each application module.
- Defining acceptance criteria for individual user stories.
- Describing successful user workflows.
- Documenting alternative and exceptional workflows.
- Defining user story priorities and release scope.
- Maintaining traceability between user stories and approved functional requirements.

The user stories shall cover both MVP functionality and approved future features.

All user stories must remain consistent with the approved PersonalHub Product Overview and Requirements Documentation.

# 2. User Roles

## 2.1 Visitor (Unauthenticated User)

### Role Description

A visitor is a person who accesses PersonalHub without registering or logging into an account.

### Responsibilities

- Explore publicly available information about PersonalHub.
- Decide whether to create a PersonalHub account.
- Initiate account registration or authentication.

### Access Permissions

- Access publicly available pages.
- Access account registration functionality.
- Access the login page.
- Initiate account authentication.

### Available Functionalities

- View publicly available pages.
- Register a new account.
- Access the login page.
- Initiate login using registered account credentials.

Visitors shall not be permitted to access protected application modules or users' personal records.

## 2.2 Registered User

### Role Description

A registered user is an authenticated person who owns and manages a PersonalHub account.

### Responsibilities

- Manage personal account and profile information.
- Organize and track personal activities and records.
- Manage information across available application modules.
- Maintain the accuracy of personal records.
- Manage account and application preferences.

### Access Permissions

- Access their own authorized application resources.
- Create, view, update, and delete their own records where supported.
- Access available application modules.
- Manage their own dashboard and module preferences.
- Use supported cross-module integrations.

### Available Functionalities

- Register, log in, and log out of PersonalHub.
- View and update profile information.
- Manage account settings and preferences.
- Record and manage income and expenses.
- Create and manage tasks and habits.
- Schedule activities and track time.
- Create and organize notes.
- Store and manage personal information.
- Create goals and track milestones.
- Create and manage shopping lists.
- Track meals and workouts.
- Maintain body profile information and measurements.
- View and customize the central dashboard.
- Access dedicated module overviews.
- Link supported records across application modules.
- Initiate password recovery and reset.
- Request account deletion.

A registered user shall not be permitted to access another user's private records or perform operations outside their assigned permissions.

## 2.3 Administrator (Operational Role)

### Role Description

An administrator is an authorized person responsible for permitted administrative and operational activities related to the maintenance, security, and recovery of PersonalHub.

For the MVP, the administrator is considered an operational role rather than a full application user role with a dedicated administrator dashboard.

### Responsibilities

- Support application maintenance and operational activities.
- Monitor relevant system and security events.
- Perform authorized backup and recovery operations.
- Support troubleshooting and investigation of system failures.
- Maintain the security and availability of application infrastructure.

### Access Permissions

- Access explicitly authorized administrative and operational functions.
- Access relevant system logs and operational information where permitted.
- Initiate and manage authorized backup and recovery operations.
- Access only the information necessary for assigned operational responsibilities.

### Available Functionalities

- Monitor relevant system and security events.
- Perform authorized database backup and recovery operations.
- Verify backup integrity.
- Support application maintenance and troubleshooting.
- Manage permitted administrative configurations.

### Restrictions

- Administrator access shall not automatically grant unrestricted access to users' private personal records.
- Access to personal information must be explicitly authorized and limited to legitimate operational requirements.
- Administrative operations shall follow applicable security and privacy controls.
- Administrative access and actions shall be appropriately restricted and monitored.

## 2.4 Role and Permission Summary

| Functionality | Visitor | Registered User | Administrator |
|---|---|---|---|
| View public pages | Yes | Yes | Yes |
| Register an account | Yes | No | No |
| Login | Yes | Yes | Yes, if an authorized account exists |
| Manage personal profile | No | Own profile | No general access |
| Access application modules | No | Own account | No general access |
| Manage personal records | No | Own records | No general access |
| Customize dashboard | No | Own dashboard | No general access |
| Perform authorized backup and recovery operations | No | No | Yes |
| Access permitted system administration functions | No | No | Yes |

## 2.5 Role-Based Access Control

PersonalHub shall enforce access permissions based on the user's authentication status and assigned role.

The following principles shall apply:

1. Visitors shall only access publicly available functionality.
2. Registered users shall access and manage their own authorized resources.
3. Administrators shall access only explicitly authorized administrative and operational functions.
4. Protected operations shall be validated on the server side.
5. Users shall not gain access to another user's records by changing identifiers or request parameters.
6. Administrative permissions shall be separated from access to private personal information.
7. Administrative actions shall be restricted and monitored according to applicable security requirements.

The application shall follow the principle of least privilege, ensuring that each role receives only the permissions necessary to perform its assigned responsibilities.

# 3. User Story Format

## 3.1 Standard User Story Structure

PersonalHub will follow the standard user story format to describe functionality from the user's perspective.

The standard format is:

**As a** [type of user],

**I want** [some functionality],

**So that** [I can achieve some benefit].

### Example

As a registered user, I want to record my expenses so that I can track where my money is being spent.

## 3.2 User Story Information

Every user story shall contain the following information:

| Field | Description |
|---|---|
| User Story ID | Unique identifier assigned to the user story. |
| Title | Short name describing the user story. |
| Module | Application module to which the story belongs. |
| Related Requirements | Functional requirement IDs associated with the story. |
| User Story | Description following the standard user story format. |
| Priority | Must Have, Should Have, or Could Have. |
| Scope | MVP or Future. |
| Acceptance Criteria | Conditions that must be satisfied for the story to be accepted. |
| Dependencies | Related stories, features, or prerequisites, where applicable. |

## 3.3 User Story Identification

Each user story shall have a unique identifier using the following format:

`US-[MODULE]-[NUMBER]`

### Module Identification Prefixes

| Prefix | Module |
|---|---|
| ACC | User & Account Management |
| MON | Money Management |
| THM | Task & Habit Management |
| TIM | Time Management |
| NOT | Notes & Personal Information |
| GOL | Goals & Planning |
| SHP | Shopping Management |
| HLT | Health & Fitness |
| DSH | Dashboard & Overview |
| INT | Cross-Module Integration |

### Example Identifiers

| Identifier | Description |
|---|---|
| US-ACC-001 | Register an account. |
| US-MON-001 | Record income. |
| US-THM-001 | Create a task. |
| US-TIM-001 | Schedule an activity. |
| US-HLT-001 | Record a meal. |

### Identification Rules

1. Every user story shall have a unique identifier.
2. Identifiers shall remain stable when a user story is updated.
3. Retired identifiers shall not be reused.
4. New user stories shall receive the next available identifier within their respective module.

## 3.4 Acceptance Criteria Format

Acceptance criteria define the conditions that must be satisfied for a user story to be considered complete.

PersonalHub will use the **Given–When–Then (Gherkin) format** to document acceptance criteria.

The format consists of:

- **Given:** Describes the initial condition or context.
- **When:** Describes the action performed by the user.
- **Then:** Describes the expected system response.

### Example

**User Story:** US-MON-001 – Record Income

```gherkin
Scenario: Successfully record income

Given the registered user is logged in
When the user enters valid income information
And saves the transaction
Then the system shall save the income record
And display the saved transaction
```

Alternative scenarios shall also be documented where necessary, including invalid information, missing required fields, and failed operations.

## 3.5 User Story Prioritization

Each user story shall be assigned an implementation priority.

| Priority | Meaning |
|---|---|
| Must Have | Essential functionality for the product's intended release. |
| Should Have | Important functionality that adds value but is not essential. |
| Could Have | Desirable functionality that can be considered as an enhancement. |

Each user story shall also have a separate release-scope classification:

- **MVP:** Planned for the initial product release.
- **Future:** Planned for a later release.

Priority and release scope shall remain consistent with the approved Requirements Documentation.

## 3.6 User Story Dependencies

Where applicable, user stories shall identify dependencies on other user stories, modules, or functionalities.

Examples:

- Recording an expense requires an authenticated user.
- Linking a task to a goal requires the relevant task and goal to exist.
- Creating a shopping-related expense depends on an actual purchase price and user confirmation.
- Viewing dashboard summaries depends on the availability of relevant module records.

Dependencies shall be documented only when they are relevant to implementing or understanding the user story.

# Section 4
All user stories present in section-4 folder inside that all modules user stories present

# 5. Normal User Workflows

## 5.1 Purpose

This section describes the normal workflows through which registered users interact with PersonalHub to accomplish common personal management activities.

While Section 4 defines individual user stories and their acceptance criteria, this section combines related user stories into complete, end-to-end user journeys.

The purpose is to:

- Explain how users interact with different application modules.
- Describe the sequence of actions involved in common activities.
- Show how individual user stories work together.
- Identify how information moves between integrated modules.
- Establish expected outcomes for normal application usage.
- Provide guidance for development, testing, and workflow validation.

The workflows in this section describe normal and successful user interactions. Alternative, invalid, and exceptional scenarios are documented separately in Section 6.

## 5.2 Account Registration and Initial Access

**Workflow ID:** WF-001

**Workflow Name:** Account Registration and Initial Access

**Objective:** Describe how a new user creates a PersonalHub account and accesses the application for the first time.

**Primary Actor:** Visitor / Registered User

**Preconditions:**
- The user can access PersonalHub.
- The user does not already have an account using the same email address.

**Main Workflow:**

1. The visitor opens PersonalHub.
2. The visitor navigates to the registration page.
3. The visitor enters the required registration information.
4. The visitor submits the registration form.
5. The system validates the submitted information.
6. The system checks whether the email address is already registered.
7. The system creates the user's account after successful validation.
8. The user navigates to the login page.
9. The user enters their registered login credentials.
10. The system authenticates the user.
11. The system grants access to the registered user's account.
12. The system opens the central dashboard.
13. The system displays all seven core modules by default for the new user.

**Expected Outcome:**

- A new PersonalHub account is successfully created.
- The user can log in using their registered credentials.
- The user can access protected application features.
- The central dashboard is displayed.
- All seven core modules are available on the dashboard by default.

**Related User Stories:**
- US-ACC-001 – Register a New PersonalHub Account.
- US-ACC-002 – Validate Registration Information.
- US-ACC-003 – Prevent Duplicate Email Registration.
- US-ACC-004 – Log In.
- US-ACC-006 – Protect Application Access.
- US-DSH-001 – Access the Central Dashboard.
- US-DSH-005 – Display All Modules by Default.

## 5.3 Daily Dashboard and Personal Activity Review

**Workflow ID:** WF-002

**Workflow Name:** Daily Dashboard and Personal Activity Review

**Objective:** Describe how a registered user reviews personal activities, summaries, and progress through the central dashboard.

**Primary Actor:** Registered User

**Preconditions:**
- The user has an active PersonalHub account.
- The user is authenticated.
- The user has access to the central dashboard.

**Main Workflow:**

1. The user logs in to PersonalHub.
2. The system displays the central dashboard.
3. The system loads the user's saved dashboard module preferences.
4. The system displays summaries from the selected modules.
5. The user reviews relevant activities, records, and progress information.
6. The user selects a dashboard summary or activity to view more information.
7. The system navigates to the relevant module overview or record.
8. The user reviews the detailed information.
9. The user performs any required action, such as creating or updating a record.
10. The user returns to the central dashboard.
11. The system reflects the latest saved information in the relevant dashboard summary.

**Expected Outcome:**

- The user can review information from multiple selected modules in one place.
- The user can navigate to relevant module features and records.
- The dashboard reflects the latest saved information.
- The user's dashboard module preferences remain unchanged.

**Related User Stories:**
- US-DSH-001 – Access the Central Dashboard.
- US-DSH-002 – View Summaries from Selected Modules.
- US-DSH-003 – Navigate from Dashboard Summaries to Relevant Modules.
- US-DSH-004 – View Updated Dashboard Information.
- US-DSH-008 – Maintain Individual Dashboard Module Preferences.
- US-DSH-009 – Access Individual Module Overviews.
- US-DSH-010 – View Activities, Summaries, and Progress in Module Overviews.
- US-DSH-011 – Navigate from Module Overviews to Relevant Features and Records.

## 5.4 Daily Task and Habit Management

**Workflow ID:** WF-003

**Workflow Name:** Daily Task and Habit Management

**Objective:** Describe how a registered user creates, organizes, completes, and reviews personal tasks and habits.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Task & Habit Management.

**Main Workflow:**

1. The user opens Task & Habit Management.
2. The user navigates to the task section.
3. The user creates a new task.
4. The user enters the task information.
5. The user assigns a priority and optional category.
6. The user sets a due date when required.
7. The user saves the task.
8. The user navigates to the habit section.
9. The user creates a new habit.
10. The user enters the habit information.
11. The user configures its frequency as daily or selected weekdays.
12. The user sets the habit's start date and optional end date.
13. The user saves the habit.
14. The system schedules habit occurrences according to the configured frequency and active date range.
15. The user reviews their tasks and scheduled habit occurrences.
16. The user updates task completion status as tasks are completed.
17. The user marks applicable habits as completed for the current day.
18. The system maintains the daily habit completion history.
19. The user reviews task status and habit progress over a selected period.

**Expected Outcome:**

- Tasks are created and organized successfully.
- Habits are configured according to the user's selected schedule.
- Habit occurrences are tracked according to their configured frequency and active dates.
- Task completion status and habit completion history are maintained.
- The user can review habit completion rates and progress over a selected period.

**Related User Stories:**
- US-THM-001 – Create a Task.
- US-THM-005 – Assign Priority to a Task.
- US-THM-006 – Set a Due Date for a Task.
- US-THM-007 – Update Task Completion Status.
- US-THM-009 – Create a Habit.
- US-THM-013 – Configure Habit Frequency.
- US-THM-014 – Configure Habit Start and End Dates.
- US-THM-015 – Schedule Habit Occurrences.
- US-THM-016 – Mark a Habit as Completed for the Current Day.
- US-THM-017 – Maintain Daily Habit Completion History.
- US-THM-019 – View Basic Habit Progress.
- US-THM-021 – View Habit Completion Rates for a Selected Period.
- US-THM-023 – Distinguish Completed, Missed, and Upcoming Habit Occurrences.

## 5.5 Daily Scheduling and Time Tracking

**Workflow ID:** WF-004

**Workflow Name:** Daily Scheduling and Time Tracking

**Objective:** Describe how a registered user schedules activities, configures reminders, and records actual time spent on activities.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Time Management.

**Main Workflow:**

1. The user opens Time Management.
2. The user opens the calendar.
3. The user selects a date for scheduling an activity.
4. The system displays the selected date.
5. The user creates a scheduled activity.
6. The user enters the activity information.
7. The user selects a start time.
8. The user specifies an end time or duration.
9. The user optionally configures a reminder.
10. The user saves the scheduled activity.
11. The user reviews the activity in the calendar.
12. When performing the activity, the user opens the time-tracking functionality.
13. The user starts the activity timer.
14. The user pauses or resumes the timer when necessary.
15. The user stops the timer when the activity is finished.
16. The system records the actual time spent.
17. The system maintains the time-tracking session history.
18. The user reviews recorded time entries and summaries.

**Alternative normal recording method:**

1. The user opens time-tracking records.
2. The user selects the option to manually record time.
3. The user enters the relevant date and time spent.
4. The user optionally associates the entry with a relevant activity.
5. The user saves the time entry.
6. The system maintains the manually recorded time entry in the user's time-tracking history.

**Expected Outcome:**

- Scheduled activities are saved and displayed in the calendar.
- Activity reminders are configured when required.
- Actual time spent is recorded through the timer or manual entry.
- Time-tracking history is maintained.
- The user can review total recorded time over a selected period.

**Related User Stories:**
- US-TIM-001 – Create a Scheduled Activity.
- US-TIM-005 – Assign a Date and Start Time to an Activity.
- US-TIM-006 – Set an Activity End Time or Duration.
- US-TIM-007 – View Activities Using Daily and Monthly Calendar Views.
- US-TIM-008 – Select a Calendar Date to View or Schedule Activities.
- US-TIM-011 – Configure Reminders for Scheduled Activities.
- US-TIM-014 – Start, Pause, Resume, and Stop an Activity Timer.
- US-TIM-015 – Record Actual Duration Using the Activity Timer.
- US-TIM-017 – Maintain Time-Tracking Session History.
- US-TIM-019 – Manually Record Time Spent on an Activity.
- US-TIM-023 – View Total Recorded Time Spent Over a Selected Period.
- US-TIM-024 – Review Time Records Over a Selected Date Range.

## 5.6 Task Scheduling and Goal Tracking

**Workflow ID:** WF-005

**Workflow Name:** Task Scheduling and Goal Tracking

**Objective:** Describe how a registered user creates goals, defines milestones, connects tasks to goals, and tracks progress.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Goals & Planning and Task & Habit Management.

**Main Workflow:**

1. The user opens Goals & Planning.
2. The user creates a new goal.
3. The user enters the goal information.
4. The user assigns a start date and target date.
5. The user optionally assigns a goal category.
6. The user saves the goal.
7. The user creates milestones associated with the goal.
8. The user enters milestone information.
9. The user saves the milestones.
10. The user opens Task & Habit Management.
11. The user creates or selects an existing task related to the goal.
12. The user links the task to the relevant goal or milestone.
13. The system establishes the relationship between the existing task and the selected goal or milestone.
14. The user reviews the linked tasks and milestones.
15. The user updates task completion status as tasks are completed.
16. The user independently updates milestone completion status.
17. The system maintains goal progress according to the selected progress calculation method.
18. The user reviews current goal progress and its history.
19. The user updates the goal status when appropriate.

**Expected Outcome:**

- Goals and milestones are created successfully.
- Existing tasks can be linked to relevant goals or milestones.
- Task and milestone records remain independently manageable.
- Goal progress is maintained using the selected progress method.
- The user can review goal status and progress history.

**Related User Stories:**
- US-GOL-001 – Create a Personal Goal.
- US-GOL-005 – Set Goal Start and Target Dates.
- US-GOL-007 – Update Goal Status.
- US-GOL-008 – Create Goal Milestones.
- US-GOL-012 – Update Milestone Completion Status.
- US-GOL-013 – Manually Record or Update Goal Progress.
- US-GOL-016 – Calculate Goal Progress Using Milestones or Manual Updates.
- US-GOL-018 – Review Goal Progress History.
- US-THM-001 – Create a Task.
- US-THM-007 – Update Task Completion Status.
- US-INT-001 – Link Existing Tasks to Goals or Milestones.
- US-INT-002 – Navigate Between Linked Tasks, Goals, and Milestones.
- US-INT-003 – Maintain Task and Goal/Milestone Relationships.

## 5.7 Income and Expense Management

**Workflow ID:** WF-006

**Workflow Name:** Income and Expense Management

**Objective:** Describe how a registered user records income and expenses and reviews personal financial summaries.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Money Management.

**Main Workflow:**

1. The user opens Money Management.
2. The user navigates to the income section.
3. The user creates a new income transaction.
4. The user enters the income amount and relevant transaction information.
5. The system uses the current date and time by default.
6. The user changes the transaction date or time when required.
7. The user assigns an appropriate predefined income category.
8. The user saves the income transaction.
9. The user navigates to the expense section.
10. The user creates a new expense transaction.
11. The user enters the expense amount and relevant transaction information.
12. The system uses the current date and time by default.
13. The user changes the transaction date or time when required.
14. The user assigns an appropriate predefined expense category.
15. The user saves the expense transaction.
16. The user opens the transaction history.
17. The user reviews income and expense transactions.
18. The user selects a daily, monthly, or custom date range.
19. The system calculates the total income and total expenses within the selected period.
20. The system calculates the difference between income and expenses.
21. The user reviews the financial summary.

**Expected Outcome:**

- Income and expense transactions are recorded successfully.
- Transactions are assigned appropriate categories.
- Transaction history is maintained chronologically.
- Financial summaries are calculated using the selected date range.
- The difference between income and expenses is displayed.
- Transactions use INR as the default currency in the MVP.

**Related User Stories:**
- US-MON-001 – Record Income.
- US-MON-002 – Assign an Income Category.
- US-MON-003 – View Income Transactions.
- US-MON-006 – Record Expenses.
- US-MON-007 – Assign an Expense Category.
- US-MON-008 – View Expense Transactions.
- US-MON-011 – View All Income and Expense Transactions Together.
- US-MON-013 – View Total Income for a Selected Period.
- US-MON-014 – View Total Expenses for a Selected Period.
- US-MON-015 – View the Difference Between Income and Expenses.
- US-MON-016 – Select a Period for Financial Summaries.
- US-MON-017 – Record and Display Transactions Using the Default INR Currency.

## 5.8 Shopping List and Purchase Tracking

**Workflow ID:** WF-007

**Workflow Name:** Shopping List and Purchase Tracking

**Objective:** Describe how a registered user creates shopping lists, adds items, tracks purchases, and reviews shopping progress.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Shopping Management.

**Main Workflow:**

1. The user opens Shopping Management.
2. The user creates a new shopping list.
3. The user enters the shopping list name and relevant information.
4. The user assigns a predefined list category.
5. The user saves the shopping list.
6. The user opens the newly created list.
7. The user adds shopping items.
8. The user enters item information, including quantity.
9. The user assigns item categories when applicable.
10. The user enters estimated prices when available.
11. The system assigns the Pending status to newly added items.
12. The user saves the items.
13. The user reviews the shopping list and its items.
14. When an item is purchased, the user updates its purchase status to Purchased.
15. The user records the actual purchase price.
16. The system updates the shopping list status according to the item statuses.
17. The user continues updating other items as purchases are completed.
18. The user reviews the purchased and remaining item counts.
19. The user reviews the overall shopping list status.

**Expected Outcome:**

- Shopping lists and items are maintained successfully.
- Items contain relevant quantity and price information.
- New items are assigned Pending status.
- Purchased items are tracked.
- The overall shopping list status is automatically updated:
  - Pending when no items have been purchased.
  - In Progress when some but not all items have been purchased.
  - Completed when all items have been purchased.
- Purchased and remaining item counts are displayed.

**Related User Stories:**
- US-SHP-001 – Create a Shopping List.
- US-SHP-002 – View Shopping Lists.
- US-SHP-005 – Assign a Category to a Shopping List.
- US-SHP-006 – Add Items to a Shopping List.
- US-SHP-007 – View Shopping List Items.
- US-SHP-008 – Edit Shopping List Items.
- US-SHP-010 – Track Item Purchase Status.
- US-SHP-011 – Automatically Update Shopping List Status.
- US-SHP-012 – View Shopping List Progress and Purchase Summary.

## 5.9 Shopping Purchase to Expense Recording

**Workflow ID:** WF-008

**Workflow Name:** Shopping Purchase to Expense Recording

**Objective:** Describe how a registered user creates a Money Management expense from an actual shopping purchase.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Shopping Management and Money Management.
- The user has a shopping item that can be marked as purchased.

**Main Workflow:**

1. The user opens an existing shopping list.
2. The user selects an item that has been purchased.
3. The user updates its status to Purchased.
4. The user enters the actual purchase price.
5. The user saves the purchase information.
6. The system offers the user an option to create a corresponding expense in Money Management.
7. The user reviews the expense creation option.
8. The user confirms expense creation.
9. The system creates an expense using the actual purchase price.
10. The system establishes a relationship between the shopping purchase and the created expense.
11. The user can open the shopping purchase details to review the linked expense.
12. The user can also open the expense details to review its related shopping purchase.

**Expected Outcome:**

- The shopping purchase is recorded successfully.
- An expense is created only after the user's explicit confirmation.
- The actual purchase price is used as the expense amount.
- The relationship between the shopping purchase and expense is maintained.
- The user can review the linked records.
- The same purchase cannot unintentionally create duplicate expenses.

**Related User Stories:**
- US-SHP-010 – Track Item Purchase Status.
- US-SHP-012 – View Shopping List Progress and Purchase Summary.
- US-MON-006 – Record Expenses.
- US-MON-008 – View Expense Transactions.
- US-INT-007 – Create a Money Management Expense from a Shopping Purchase.
- US-INT-008 – Review Shopping Purchase and Expense Relationships.
- US-INT-009 – Prevent Duplicate Expenses from Shopping Purchases.

## 5.10 Health and Fitness Tracking

**Workflow ID:** WF-009

**Workflow Name:** Health and Fitness Tracking

**Objective:** Describe how a registered user maintains body profile information, records meals and workouts, and reviews health and fitness progress.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Health & Fitness.

**Main Workflow:**

1. The user opens Health & Fitness.
2. The user reviews their existing shared body profile information.
3. The user enters or updates available profile attributes, such as sex, height, and optional date of birth.
4. The system saves the shared profile information.
5. The user navigates to meal tracking.
6. The user records a meal.
7. The user enters the meal name, meal type, food description, and quantity or portion.
8. The system uses the current date and time by default.
9. The user optionally changes the meal date and time.
10. The user optionally enters a calorie amount manually.
11. The user optionally attaches meal photos.
12. The user saves the meal.
13. The user navigates to workout tracking.
14. The user records a workout or exercise.
15. The user enters relevant information, such as workout type, activity or exercise name, and duration.
16. For general activities, the user optionally records distance and notes.
17. For structured exercises, the user records sets, repetitions, and optional weight.
18. The user optionally attaches workout photos.
19. The user saves the workout.
20. The user navigates to body measurements.
21. The user records weight or another supported body measurement.
22. The user enters the measurement value and appropriate unit.
23. The system uses the current date and time by default.
24. The user changes the measurement date or time when required.
25. The user saves the measurement record.
26. The user reviews meal history, workout history, and body measurement history.
27. The user reviews available health and fitness summaries and progress information.

**Expected Outcome:**

- Shared body profile information is maintained consistently across relevant application sections.
- Meal records are saved with relevant information.
- Workout and exercise records are maintained.
- Body measurements are stored as dated historical records.
- The user can review health and fitness history over selected periods.
- The user can review available body measurement changes and progress.

**Related User Stories:**
- US-HLT-001 – Record a Meal.
- US-HLT-002 – View Recorded Meals.
- US-HLT-005 – Attach Photos to Meals.
- US-HLT-007 – Record a Workout.
- US-HLT-008 – View Recorded Workouts.
- US-HLT-011 – Attach Photos to Workouts.
- US-HLT-013 – Maintain Personal Body Profile Information.
- US-HLT-014 – Maintain a Shared Body Profile Across Application Sections.
- US-HLT-015 – Record Body Measurements.
- US-HLT-016 – View Recorded Body Measurements.
- US-HLT-019 – Review Historical Body Measurements.
- US-HLT-021 – View a Body Measurement Overview and Progress.
- US-HLT-024 – View a Combined Health & Fitness Overview.
- US-INT-010 – Maintain Shared Profile Information Across Application Sections.

## 5.11 Notes and Personal Information Management

**Workflow ID:** WF-010

**Workflow Name:** Notes and Personal Information Management

**Objective:** Describe how a registered user creates, organizes, searches, and maintains personal notes and general personal information.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Notes & Personal Information.

**Main Workflow:**

1. The user opens Notes & Personal Information.
2. The user navigates to the notes section.
3. The user creates a new note.
4. The user enters the note title and content.
5. The user assigns a predefined or user-created category.
6. The user saves the note.
7. The system records the note's creation date and time.
8. The system maintains its last-updated date and time.
9. The user can view the saved note.
10. The user can search for notes using their title or content.
11. The user can edit or delete an existing note when required.
12. The user navigates to the general personal information section.
13. The user stores relevant personal information, such as contact details, important dates, or document reference information.
14. The user saves the information.
15. The user can later view, update, or delete the stored personal information.

**Expected Outcome:**

- Personal notes are created and maintained successfully.
- Notes can be organized using categories.
- Notes can be searched using their title or content.
- Creation and last-updated timestamps are maintained.
- General personal information is stored separately from personal notes.
- The user can access and manage their stored information securely.

**Related User Stories:**
- US-NOT-001 – Create a Personal Note.
- US-NOT-002 – View Personal Notes.
- US-NOT-003 – Edit Personal Notes.
- US-NOT-005 – Maintain Note Creation and Last-Updated Timestamps.
- US-NOT-006 – Organize Notes Using Categories.
- US-NOT-007 – Search Notes by Title or Content.
- US-NOT-008 – Store General Personal Information.
- US-NOT-009 – View Stored Personal Information.
- US-NOT-010 – Edit Stored Personal Information.
- US-NOT-012 – Access Notes and Personal Information Securely.

## 5.12 Workflow Summary

The following table summarizes the normal user workflows covered in this section.

| Workflow ID | Workflow Name | Primary Modules |
|---|---|---|
| WF-001 | Account Registration and Initial Access | User & Account Management, Dashboard |
| WF-002 | Daily Dashboard and Personal Activity Review | Dashboard & Overview |
| WF-003 | Daily Task and Habit Management | Task & Habit Management |
| WF-004 | Daily Scheduling and Time Tracking | Time Management |
| WF-005 | Task Scheduling and Goal Tracking | Goals & Planning, Task & Habit Management |
| WF-006 | Income and Expense Management | Money Management |
| WF-007 | Shopping List and Purchase Tracking | Shopping Management |
| WF-008 | Shopping Purchase to Expense Recording | Shopping Management, Money Management |
| WF-009 | Health and Fitness Tracking | Health & Fitness |
| WF-010 | Notes and Personal Information Management | Notes & Personal Information |

### 5.13 Workflow Coverage Notes

1. These workflows represent common successful user journeys and do not replace the detailed acceptance criteria in Section 4.
2. A workflow may use multiple user stories from the same module or different modules.
3. Optional actions, such as assigning categories, configuring reminders, attaching photos, and recording additional information, are performed when relevant to the user's needs.
4. Cross-module relationships must follow the integration rules defined in Section 4.10.
5. Users can use application modules independently without establishing cross-module relationships.
6. Alternative paths, validation failures, cancellations, and exceptional situations are documented in Section 6.

The workflows in this section establish the normal usage paths for the PersonalHub MVP and provide a foundation for defining alternative and exceptional workflows.

# 6. Alternative and Exceptional Workflows

## 6.1 Purpose

This section describes alternative and exceptional workflows that may occur when users interact with PersonalHub.

While Section 5 documents normal and successful user journeys, this section explains how the application should behave when users:

- Enter invalid or incomplete information.
- Cancel an operation.
- Attempt to access unavailable or unauthorized information.
- Update or delete existing records.
- Encounter unexpected application interruptions.
- Perform actions involving linked records across different modules.

The purpose is to ensure that PersonalHub handles these situations consistently while protecting user information, maintaining data integrity, and providing appropriate feedback.

The workflows in this section are based on the approved functional and non-functional requirements and do not introduce additional product functionality.

## 6.2 Registration Validation and Duplicate Account Handling

**Workflow ID:** WF-ALT-001

**Workflow Name:** Registration Validation and Duplicate Account Handling

**Objective:** Describe how the system handles invalid registration information and attempts to register using an existing email address.

**Primary Actor:** Visitor

**Preconditions:**
- The visitor can access the registration page.
- The visitor does not have an authenticated session.

**Alternative or Exceptional Triggers:**
- Required registration information is missing.
- Registration information contains invalid values.
- The submitted email address is already registered.

**Workflow Steps:**

1. The visitor opens the registration page.
2. The visitor enters registration information.
3. The visitor submits the registration form.
4. The system validates the submitted information.
5. If required information is missing or invalid, the system identifies the relevant validation errors.
6. The system displays appropriate validation feedback.
7. The visitor corrects the information.
8. The visitor submits the registration form again.
9. The system checks whether the email address is already registered.
10. If the email address already exists, the system prevents duplicate account creation.
11. The system informs the visitor that the email address cannot be used for another registration.
12. The visitor can return to the registration form and provide another valid email address.

**Expected Outcome:**

- Invalid registration information is not accepted.
- Appropriate validation feedback is displayed.
- Duplicate email registration is prevented.
- No additional account is created from an invalid or duplicate registration attempt.
- The visitor can correct the information and retry registration.

**Related User Stories:**
- US-ACC-001 – Register a New PersonalHub Account.
- US-ACC-002 – Validate Registration Information.
- US-ACC-003 – Prevent Duplicate Email Registration.

## 6.3 Authentication and Password Recovery

**Workflow ID:** WF-ALT-002

**Workflow Name:** Authentication and Password Recovery

**Objective:** Describe how the system handles unsuccessful login attempts and password recovery.

**Primary Actor:** Registered User

**Preconditions:**
- The user has a registered PersonalHub account.
- The user can access the login or password recovery interface.

**Alternative or Exceptional Triggers:**
- Incorrect login credentials are entered.
- The user cannot remember their password.
- The password recovery mechanism is invalid or expired.

**Workflow Steps:**

**Alternative A – Incorrect Login Credentials**

1. The user opens the login page.
2. The user enters login credentials.
3. The user submits the login form.
4. The system attempts to authenticate the user.
5. If the credentials are incorrect, the system rejects the authentication request.
6. The system displays an appropriate authentication error.
7. The user can correct the credentials and try again.

**Alternative B – Password Recovery**

1. The user opens the login page.
2. The user selects the forgot password option.
3. The user provides their registered email address.
4. The system processes the password recovery request.
5. The system sends a secure, time-limited password recovery mechanism to the registered email address.
6. The user accesses the password recovery mechanism.
7. The user provides a new password.
8. The system validates the password according to the applicable password requirements.
9. The system processes the password reset.
10. The user can log in using the updated password.

**Alternative C – Invalid or Expired Recovery Mechanism**

1. The user attempts to access the password recovery mechanism.
2. The system validates the recovery mechanism.
3. If it is invalid or expired, the system prevents the password reset.
4. The system displays appropriate feedback.
5. The user can initiate another password recovery request.

**Expected Outcome:**

- Incorrect login credentials do not grant application access.
- Appropriate authentication feedback is displayed.
- Password recovery is performed through the registered email address.
- Invalid or expired recovery mechanisms cannot be used to reset the password.
- The password is not reset unless the recovery process is successfully completed.

**Related User Stories:**
- US-ACC-004 – Log In.
- US-ACC-011 – Request Password Recovery.
- US-ACC-012 – Reset Password Using a Secure Recovery Mechanism.

## 6.4 Account Deletion

**Workflow ID:** WF-ALT-003

**Workflow Name:** Account Deletion

**Objective:** Describe how the system handles account deletion requests, including user cancellation and confirmation.

**Primary Actor:** Registered User

**Preconditions:**
- The user has an active PersonalHub account.
- The user is authenticated.
- The user can access account settings.

**Alternative or Exceptional Triggers:**
- The user initiates account deletion but cancels the operation.
- The user confirms account deletion.

**Workflow Steps:**

**Alternative A – Cancel Account Deletion**

1. The user opens account settings.
2. The user selects the account deletion option.
3. The system displays the account deletion confirmation interface.
4. The user reviews the deletion information.
5. The user cancels the deletion operation.
6. The system stops the deletion process.
7. The account and its existing personal information remain available.

**Alternative B – Confirm Account Deletion**

1. The user opens account settings.
2. The user selects the account deletion option.
3. The system displays the account deletion confirmation interface.
4. The user reviews the deletion information.
5. The user confirms account deletion.
6. The system processes the deletion request.
7. The system deletes the account and associated personal data, except information required for legal or legitimate operational reasons.
8. The system prevents further access using the deleted account.

**Expected Outcome:**

- Cancelling account deletion does not affect the existing account.
- Confirming account deletion initiates the approved deletion process.
- Associated personal data is deleted according to the approved requirements.
- Information subject to legitimate retention requirements is handled appropriately.
- The deleted account cannot continue accessing protected application features.

**Related User Stories:**
- US-ACC-013 – Request and Confirm Account Deletion.
- US-ACC-014 – Delete Account and Associated Personal Data.

## 6.5 Invalid Record Creation and Validation

**Workflow ID:** WF-ALT-004

**Workflow Name:** Invalid Record Creation and Validation

**Objective:** Describe how the system handles invalid or incomplete information when users create records in different application modules.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access the relevant application module.
- The user is attempting to create a record.

**Alternative or Exceptional Triggers:**
- Required information is missing.
- Entered values do not satisfy validation requirements.
- An amount or measurement contains an invalid value.
- A date or time does not satisfy the applicable validation rules.

**Workflow Steps:**

1. The user opens the relevant module.
2. The user selects the option to create a record.
3. The system displays the relevant record creation interface.
4. The user enters the required information.
5. The user submits the record.
6. The system validates the submitted information.
7. If the information is invalid or incomplete, the system rejects the invalid submission.
8. The system identifies the relevant validation errors.
9. The system displays appropriate feedback.
10. The user corrects the information.
11. The user submits the record again.
12. The system validates the corrected information.
13. If all required validation rules are satisfied, the system saves the record.

**Expected Outcome:**

- Invalid or incomplete records are not saved.
- Appropriate validation feedback is provided.
- The user can correct invalid information and retry.
- Valid records are saved successfully.
- Existing records are not unintentionally affected by an unsuccessful creation attempt.

**Related User Stories:**
- US-ACC-002 – Validate Registration Information.
- US-MON-001 – Record Income.
- US-MON-006 – Record Expenses.
- US-THM-001 – Create a Task.
- US-THM-009 – Create a Habit.
- US-TIM-001 – Create a Scheduled Activity.
- US-NOT-001 – Create a Personal Note.
- US-GOL-001 – Create a Personal Goal.
- US-SHP-001 – Create a Shopping List.
- US-SHP-006 – Add Items to a Shopping List.
- US-HLT-001 – Record a Meal.
- US-HLT-007 – Record a Workout.
- US-HLT-015 – Record Body Measurements.

## 6.6 Record Update and Deletion

**Workflow ID:** WF-ALT-005

**Workflow Name:** Record Update and Deletion

**Objective:** Describe how the system handles record updates, cancelled changes, and record deletion across application modules.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user has access to the relevant module.
- The record exists and is accessible to the user.

**Alternative or Exceptional Triggers:**
- The user submits invalid updated information.
- The user cancels an update.
- The user deletes an existing record.

**Workflow Steps:**

**Alternative A – Invalid Record Update**

1. The user opens an existing record.
2. The user selects the edit option.
3. The system displays the existing record information.
4. The user modifies the information.
5. The user submits the changes.
6. The system validates the updated information.
7. If the information is invalid, the system rejects the update.
8. The system displays appropriate validation feedback.
9. The user corrects the information and submits the changes again.

**Alternative B – Cancel Record Update**

1. The user opens an existing record.
2. The user selects the edit option.
3. The user modifies the information.
4. The user cancels the operation before saving.
5. The system does not apply the unsaved changes.
6. The existing saved record remains unchanged.

**Alternative C – Delete an Existing Record**

1. The user opens an existing record.
2. The user selects the delete option.
3. The system processes the deletion request.
4. The record is deleted according to the relevant module's functionality.
5. The system updates the relevant record listing, summary, or overview.
6. If the record has relationships with other modules, the system follows the applicable cross-module relationship rules.

**Expected Outcome:**

- Invalid updates are rejected.
- Cancelling an update preserves the previously saved information.
- Successful updates modify the relevant record.
- Deleted records are no longer displayed as active records.
- Related records are handled according to the approved cross-module integration rules.

**Related User Stories:**
- US-MON-004 – Edit Income Transactions.
- US-MON-005 – Delete Income Transactions.
- US-MON-009 – Edit Expense Transactions.
- US-MON-010 – Delete Expense Transactions.
- US-THM-003 – Edit Task Information.
- US-THM-004 – Delete a Task.
- US-THM-011 – Edit Habit Information.
- US-THM-012 – Delete a Habit.
- US-TIM-003 – Edit Scheduled Activities.
- US-TIM-004 – Delete Scheduled Activities.
- US-NOT-003 – Edit Personal Notes.
- US-NOT-004 – Delete Personal Notes.
- US-GOL-003 – Edit Goal Information.
- US-GOL-004 – Delete a Goal.
- US-SHP-003 – Edit Shopping List Information.
- US-SHP-004 – Delete a Shopping List.
- US-HLT-003 – Edit Meal Information.
- US-HLT-004 – Delete a Recorded Meal.
- US-HLT-009 – Edit Workout Information.
- US-HLT-010 – Delete a Recorded Workout.

## 6.7 Habit Scheduling and Missed Occurrences

**Workflow ID:** WF-ALT-006

**Workflow Name:** Habit Scheduling and Missed Occurrences

**Objective:** Describe how the system handles habit occurrences when users change their schedules, miss scheduled days, or review dates on which a habit is not scheduled.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user has created a habit.
- The habit has a configured frequency and active date range.

**Alternative or Exceptional Triggers:**
- A scheduled habit occurrence is not completed.
- The selected date is not part of the habit schedule.
- The user changes the habit frequency or active dates.
- The user reviews a period containing completed, missed, or upcoming occurrences.

**Workflow Steps:**

**Alternative A – Missed Scheduled Occurrence**

1. The system identifies a scheduled habit occurrence.
2. The user does not mark the habit as completed on the scheduled date.
3. The scheduled date passes.
4. The system identifies the occurrence as missed.
5. The user opens the habit history.
6. The system displays the occurrence as missed.

**Alternative B – Unscheduled Date**

1. The user opens the habit history.
2. The user selects a date on which the habit was not scheduled.
3. The system identifies that no occurrence was scheduled for that date.
4. The system does not classify the date as a missed occurrence.

**Alternative C – Change Habit Schedule**

1. The user opens an existing habit.
2. The user modifies its frequency or active date range.
3. The user saves the updated schedule.
4. The system applies the updated schedule to the relevant occurrences.
5. Previously recorded completion history remains preserved.
6. The user reviews the habit history using the updated schedule.

**Alternative D – Review Habit Occurrence Status**

1. The user opens habit completion history.
2. The user selects a date or period.
3. The system reviews scheduled occurrences within the selected period.
4. The system distinguishes completed, missed, and upcoming scheduled occurrences.
5. The system displays the relevant completion information.

**Expected Outcome:**

- Missed status applies only to scheduled occurrences whose dates have passed without completion.
- Unscheduled dates are not classified as missed.
- Upcoming scheduled occurrences are distinguished from completed and missed occurrences.
- Habit schedule changes do not rewrite previously recorded completion history.
- Completion rates are calculated using scheduled occurrences within the selected period.

**Related User Stories:**
- US-THM-013 – Configure Habit Frequency.
- US-THM-014 – Configure Habit Start and End Dates.
- US-THM-015 – Schedule Habit Occurrences.
- US-THM-016 – Mark a Habit as Completed for the Current Day.
- US-THM-017 – Maintain Daily Habit Completion History.
- US-THM-021 – View Habit Completion Rates for a Selected Period.
- US-THM-022 – Review Habit Completion History Over a Selected Period.
- US-THM-023 – Distinguish Completed, Missed, and Upcoming Habit Occurrences.

## 6.8 Goal and Milestone Progress Exceptions

**Workflow ID:** WF-ALT-007

**Workflow Name:** Goal and Milestone Progress Exceptions

**Objective:** Describe how the system handles goal progress when milestones are unavailable, milestone records change, or the goal target date passes.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user has access to Goals & Planning.
- The user has created a goal.

**Alternative or Exceptional Triggers:**
- A goal has no milestones.
- A milestone is deleted.
- The user switches between milestone-based and manual progress.
- A goal passes its target date without completion.

**Workflow Steps:**

**Alternative A – Goal Without Milestones**

1. The user opens a goal that does not contain milestones.
2. The user selects or reviews the goal progress information.
3. The system identifies that no milestones are available for milestone-based calculation.
4. The system does not perform a division using zero milestones.
5. The user can use the supported manual progress update method.

**Alternative B – Delete a Milestone**

1. The user opens a goal containing milestones.
2. The user selects an existing milestone.
3. The user deletes the milestone.
4. The system removes the milestone.
5. The system updates the milestone-based progress calculation using the remaining milestones when applicable.
6. The system preserves the parent goal.
7. Any linked task relationships are handled according to the cross-module integration rules.

**Alternative C – Change Progress Calculation Method**

1. The user opens the goal progress section.
2. The user selects the supported progress calculation method.
3. The user chooses milestone-based or manual progress.
4. The system uses the selected method to determine the displayed current progress.
5. The system does not implicitly combine milestone-based and manual progress values.
6. The system maintains the relevant progress history.

**Alternative D – Goal Passes Its Target Date**

1. The user has an active goal with a target date.
2. The target date passes.
3. The goal has not been marked Completed or Cancelled.
4. The system identifies the goal as having passed its target date.
5. The user opens the goal overview.
6. The system displays the relevant goal information and status.

**Expected Outcome:**

- Goals without milestones do not produce invalid progress calculations.
- Milestone deletion is reflected in milestone-based progress.
- Goal records remain independent of their milestone records.
- The selected progress method determines the displayed progress.
- Past-target goals are identified when their target date has passed and their status is neither Completed nor Cancelled.

**Related User Stories:**
- US-GOL-007 – Update Goal Status.
- US-GOL-011 – Delete Goal Milestones.
- US-GOL-013 – Manually Record or Update Goal Progress.
- US-GOL-014 – View Current Goal Progress.
- US-GOL-015 – Maintain Goal Progress History.
- US-GOL-016 – Calculate Goal Progress Using Milestones or Manual Updates.
- US-GOL-019 – Identify Goals That Have Passed Their Target Dates.
- US-INT-003 – Maintain Task and Goal/Milestone Relationships.

## 6.9 Interrupted and Manually Recorded Time Tracking

**Workflow ID:** WF-ALT-008

**Workflow Name:** Interrupted and Manually Recorded Time Tracking

**Objective:** Describe how the system handles paused timers, interrupted time-tracking sessions, and manual time entries.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Time Management.

**Alternative or Exceptional Triggers:**
- The user pauses a running timer.
- The user resumes a paused timer.
- The application experiences a temporary interruption.
- The user records time manually instead of using a timer.
- The user updates or deletes a manual time entry.

**Workflow Steps:**

**Alternative A – Pause and Resume Timer**

1. The user starts an activity timer.
2. The user pauses the timer.
3. The system stops counting active time while the timer is paused.
4. The user resumes the timer.
5. The system continues recording active time.
6. The user stops the timer.
7. The system records the actual active duration.

**Alternative B – Interrupted Time-Tracking Session**

1. The user starts or resumes a time-tracking session.
2. The application experiences a temporary interruption.
3. The system handles the interruption according to the approved time-tracking and recovery behaviour.
4. The user returns to the application.
5. The system restores recoverable session information where possible.
6. The user reviews the available time-tracking information.
7. The user continues or completes the applicable recording process.

**Alternative C – Manually Record Time**

1. The user opens time-tracking records.
2. The user selects manual time entry.
3. The user enters the date and actual time spent.
4. The user optionally associates the entry with a relevant activity.
5. The user saves the entry.
6. The system maintains the manual entry in time-tracking history.

**Alternative D – Edit or Delete Manual Time Entry**

1. The user opens the time-tracking history.
2. The user selects a manually recorded time entry.
3. The user chooses to edit or delete the entry.
4. If the user edits the entry, the system validates and saves the updated information.
5. If the user deletes the entry, the system removes it from the time-tracking history.
6. The system updates relevant time summaries.

**Expected Outcome:**

- Paused time is excluded from the actual active duration.
- Resuming a timer continues active time tracking.
- Recoverable information is handled according to the approved recovery behaviour.
- Manual time entries are maintained separately from timer-generated sessions.
- Editing or deleting manual entries updates the relevant time records and summaries.

**Related User Stories:**
- US-TIM-014 – Start, Pause, Resume, and Stop an Activity Timer.
- US-TIM-015 – Record Actual Duration Using the Activity Timer.
- US-TIM-017 – Maintain Time-Tracking Session History.
- US-TIM-018 – View Time-Tracking Session History.
- US-TIM-019 – Manually Record Time Spent on an Activity.
- US-TIM-020 – Edit Manually Recorded Time Entries.
- US-TIM-021 – Delete Manually Recorded Time Entries.

## 6.10 Shopping Purchase and Expense Exceptions

**Workflow ID:** WF-ALT-009

**Workflow Name:** Shopping Purchase and Expense Exceptions

**Objective:** Describe how the system handles shopping purchases when actual purchase prices are unavailable, users decline expense creation, or duplicate expenses are attempted.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access Shopping Management.
- Money Management is available.

**Alternative or Exceptional Triggers:**
- The user marks an item as purchased without entering an actual purchase price.
- The user declines expense creation.
- The user attempts to create another expense from an existing purchase.
- The user updates purchase information after recording an expense.

**Workflow Steps:**

**Alternative A – Missing Actual Purchase Price**

1. The user opens a shopping list.
2. The user marks an item as Purchased.
3. The user does not enter an actual purchase price.
4. The user saves the purchase information.
5. The system does not create a financial expense automatically.
6. The system does not substitute the estimated price for the actual purchase price.

**Alternative B – Decline Expense Creation**

1. The user marks an item as Purchased.
2. The user records its actual purchase price.
3. The system offers expense creation.
4. The user declines or cancels the expense creation.
5. The system retains the shopping purchase information.
6. The system does not create a Money Management expense.

**Alternative C – Attempt Duplicate Expense Creation**

1. The user opens a shopping purchase that already has a linked expense.
2. The user attempts to create another expense from the same purchase.
3. The system identifies the existing expense relationship.
4. The system prevents unintended duplicate expense creation.
5. The system allows the user to review the existing linked expense.

**Alternative D – Update Purchase Information**

1. The user opens a purchased shopping item.
2. The user updates its purchase information.
3. The system saves the updated shopping purchase information.
4. The system maintains the relationship with the corresponding expense where applicable.
5. The system reflects relevant updated information in the involved modules.

**Expected Outcome:**

- An expense is not created without the required actual purchase price and user confirmation.
- Declining expense creation does not affect the shopping purchase.
- Duplicate expenses are prevented.
- Existing purchase-to-expense relationships are maintained.
- Relevant updates are reflected across Shopping Management and Money Management.

**Related User Stories:**
- US-SHP-008 – Edit Shopping List Items.
- US-SHP-010 – Track Item Purchase Status.
- US-MON-006 – Record Expenses.
- US-INT-007 – Create a Money Management Expense from a Shopping Purchase.
- US-INT-008 – Review Shopping Purchase and Expense Relationships.
- US-INT-009 – Prevent Duplicate Expenses from Shopping Purchases.

## 6.11 Linked Record Changes and Deletion

**Workflow ID:** WF-ALT-010

**Workflow Name:** Linked Record Changes and Deletion

**Objective:** Describe how the system handles changes and deletions involving records connected across application modules.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- Relevant records exist in the involved modules.
- A cross-module relationship has been established.

**Alternative or Exceptional Triggers:**
- The user deletes one of the linked records.
- The user updates a linked record.
- A relationship becomes invalid because a linked record is unavailable.

**Workflow Steps:**

**Alternative A – Delete a Linked Task**

1. The user opens a task linked to a goal, milestone, or scheduled activity.
2. The user deletes the task.
3. The system removes the task.
4. The system removes the associated relationships.
5. The system retains the related goal, milestone, or scheduled activity records.

**Alternative B – Delete a Linked Goal or Milestone**

1. The user opens a goal or milestone linked to a task.
2. The user deletes the goal or milestone.
3. The system removes the selected record.
4. The system removes the associated task relationship.
5. The system retains the task record.

**Alternative C – Delete a Scheduled Activity Linked to a Task**

1. The user opens a scheduled activity linked to a task.
2. The user deletes the scheduled activity.
3. The system removes the scheduled activity.
4. The system removes the associated relationship.
5. The system retains the task record.

**Alternative D – Update a Linked Record**

1. The user opens a linked record.
2. The user updates its information.
3. The system saves the updated record.
4. The system retains the existing relationship unless the relationship itself is explicitly changed.
5. The system reflects relevant information in the involved modules.

**Alternative E – Invalid Linked Record**

1. The user attempts to access a linked record.
2. The system determines that the record is unavailable or no longer accessible.
3. The system does not allow access to the unavailable record.
4. The system handles the associated relationship according to the applicable relationship integrity rules.

**Expected Outcome:**

- Deleting one linked record does not automatically delete other independent records.
- Associated relationships are removed when necessary.
- Updating a linked record does not unintentionally break its relationship.
- Invalid relationships are not maintained as valid connections.
- The involved modules remain independently usable.

**Related User Stories:**
- US-INT-001 – Link Existing Tasks to Goals or Milestones.
- US-INT-003 – Maintain Task and Goal/Milestone Relationships.
- US-INT-004 – Link a Task to a Scheduled Activity.
- US-INT-006 – Maintain Task and Scheduled Activity Relationships.
- US-INT-011 – Maintain Valid Relationships Between Application Modules.
- US-INT-012 – Preserve Independent Module Functionality.

## 6.12 Shared Profile Information Updates

**Workflow ID:** WF-ALT-011

**Workflow Name:** Shared Profile Information Updates

**Objective:** Describe how the system handles updates to shared personal profile information and maintains consistency across relevant application sections.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- Shared profile information exists or can be entered.
- The user can access an authorized section where the information is maintained.

**Alternative or Exceptional Triggers:**
- The user updates shared profile information.
- The user accesses the same information from another application section.
- An invalid profile value is submitted.

**Workflow Steps:**

1. The user opens a section containing shared profile information.
2. The user selects the option to update the information.
3. The user modifies an attribute such as height, sex, or date of birth.
4. The user submits the changes.
5. The system validates the updated information.
6. If the information is valid, the system saves it to the shared profile source.
7. The user opens another application section that uses the same attribute.
8. The system displays the latest saved value.
9. The user can review the updated information from the relevant sections.

**Alternative – Invalid Profile Information**

1. The user enters an invalid profile value.
2. The user submits the changes.
3. The system rejects the invalid update.
4. The system displays appropriate validation feedback.
5. The user can correct the value and submit the changes again.

**Expected Outcome:**

- Shared profile information is maintained using one source.
- Valid updates are reflected across relevant application sections.
- Invalid updates are not saved.
- Historical body measurement records remain independently maintained.
- Separate sections do not display conflicting copies of the same shared profile attribute.

**Related User Stories:**
- US-ACC-008 – Update Personal Profile Information.
- US-HLT-013 – Maintain Personal Body Profile Information.
- US-HLT-014 – Maintain a Shared Body Profile Across Application Sections.
- US-INT-010 – Maintain Shared Profile Information Across Application Sections.

## 6.13 Dashboard Empty States and Module Selection

**Workflow ID:** WF-ALT-012

**Workflow Name:** Dashboard Empty States and Module Selection

**Objective:** Describe how the system handles dashboard situations where modules contain no records or users have removed modules from their central dashboard.

**Primary Actor:** Registered User

**Preconditions:**
- The user is authenticated.
- The user can access the central dashboard.

**Alternative or Exceptional Triggers:**
- A selected module has no records.
- The user removes all modules from the central dashboard.
- The user accesses a module hidden from the dashboard.
- The user adds a previously removed module again.

**Workflow Steps:**

**Alternative A – Selected Module Has No Records**

1. The user opens the central dashboard.
2. The system loads the selected modules.
3. A selected module does not contain any records.
4. The system displays an appropriate empty state for that module.
5. The system provides a relevant action to begin using the module.

**Alternative B – No Modules Selected**

1. The user opens dashboard module selection.
2. The user removes all modules from the central dashboard.
3. The user saves the selection.
4. The user opens the central dashboard.
5. The system displays an appropriate empty dashboard state.
6. The system provides an option to select modules for display.

**Alternative C – Access a Hidden Module**

1. The user removes a module from the central dashboard.
2. The user saves the updated dashboard preferences.
3. The user navigates to the hidden module through application navigation.
4. The system opens the individual module overview.
5. The module's existing records and functionality remain available.

**Alternative D – Add a Previously Removed Module**

1. The user opens dashboard module selection.
2. The user selects a previously removed module.
3. The user saves the updated preferences.
4. The system adds the module to the central dashboard.
5. The system displays its relevant information using existing module records.

**Expected Outcome:**

- Empty states are displayed when relevant information is unavailable.
- Users can access appropriate actions to begin using empty modules.
- Removing all dashboard modules does not disable the application modules.
- Hidden modules remain accessible through application navigation.
- Adding a previously removed module restores its dashboard visibility without deleting or recreating records.

**Related User Stories:**
- US-DSH-005 – Display All Modules by Default.
- US-DSH-006 – Select Modules to Display on the Dashboard.
- US-DSH-007 – Add or Remove Modules from the Dashboard.
- US-DSH-008 – Maintain Individual Dashboard Module Preferences.
- US-DSH-009 – Access Individual Module Overviews.
- US-DSH-012 – Display Appropriate Empty States and Updated Module Information.

## 6.14 Session and Access Exceptions

**Workflow ID:** WF-ALT-013

**Workflow Name:** Session and Access Exceptions

**Objective:** Describe how the system handles expired sessions and unauthorized access attempts.

**Primary Actor:** Registered User

**Preconditions:**
- The user has a PersonalHub account.
- The user attempts to access a protected application feature.

**Alternative or Exceptional Triggers:**
- The user's authenticated session expires.
- The user attempts to access another user's information.
- The user attempts to access a protected feature without authentication.

**Workflow Steps:**

**Alternative A – Session Expiration**

1. The user logs in to PersonalHub.
2. The user remains inactive for a period that reaches the configured session expiration limit.
3. The system expires the authenticated session according to the approved security configuration.
4. The user attempts to access a protected application feature.
5. The system identifies that the session is no longer valid.
6. The system prevents access to the protected feature.
7. The user is directed to the appropriate authentication flow.
8. The user can log in again to continue using PersonalHub.

**Alternative B – Unauthorized Access to Another User's Records**

1. The user is authenticated.
2. The user attempts to access a record that belongs to another user.
3. The system checks the user's authorization.
4. The system identifies that the user does not have permission to access the record.
5. The system denies the request.
6. The system does not expose the other user's private information.

**Alternative C – Unauthenticated Protected Resource Access**

1. The user is not authenticated.
2. The user attempts to open a protected application feature or resource.
3. The system checks the authentication state.
4. The system prevents access.
5. The system directs the user to the appropriate authentication flow.

**Expected Outcome:**

- Expired sessions cannot access protected resources.
- Unauthenticated users cannot access private application information.
- Users cannot access records belonging to other users without authorization.
- User data isolation is maintained.
- Appropriate authentication or authorization feedback is provided.

**Related User Stories:**
- US-ACC-004 – Log In.
- US-ACC-005 – Log Out.
- US-ACC-006 – Protect Application Access.
- US-NOT-012 – Access Notes and Personal Information Securely.
- US-INT-011 – Maintain Valid Relationships Between Application Modules.

## 6.15 Application Errors and Data Recovery

**Workflow ID:** WF-ALT-014

**Workflow Name:** Application Errors and Data Recovery

**Objective:** Describe how the system handles unexpected application failures, unsuccessful data operations, and recovery situations.

**Primary Actor:** Registered User / Administrator

**Preconditions:**
- PersonalHub is deployed and accessible.
- The user or administrator has the appropriate permissions for the relevant operation.

**Alternative or Exceptional Triggers:**
- A record save operation fails.
- A temporary application interruption occurs.
- A major infrastructure failure affects application availability.
- An administrator needs to restore application data from a backup.

**Workflow Steps:**

**Alternative A – Failed Record Save**

1. The user creates or updates a record.
2. The user submits the information.
3. The application attempts to save the record.
4. The save operation fails because of an application or infrastructure error.
5. The system displays an appropriate error message.
6. The system does not report the operation as successfully completed.
7. The user can retry the operation when the application is available.
8. The system maintains data integrity and prevents unintended duplicate records.

**Alternative B – Temporary Application Interruption**

1. The user is performing an operation in PersonalHub.
2. A temporary interruption affects application availability.
3. The application handles the interruption according to its recovery behaviour.
4. The user attempts to access the application again after service becomes available.
5. The system restores access to the application.
6. Persisted records remain available.
7. Recoverable information is handled according to the relevant recovery requirements.

**Alternative C – Major Infrastructure Failure and Backup Recovery**

1. A major infrastructure failure affects application data or availability.
2. The administrator initiates the authorized recovery process.
3. The administrator identifies the appropriate available backup.
4. The system or authorized recovery process restores the required data.
5. The administrator verifies the integrity of the restored data.
6. The application is made available after the recovery process is completed.
7. The system resumes normal operations.

**Expected Outcome:**

- Failed operations are not incorrectly reported as successful.
- Appropriate error feedback is provided.
- Data integrity is maintained during unsuccessful operations.
- Persisted data remains available after temporary interruptions.
- Authorized administrators can perform backup and recovery activities.
- Restored data is checked for integrity before normal operations resume.

**Related User Stories:**
- US-ACC-006 – Protect Application Access.
- US-TIM-014 – Start, Pause, Resume, and Stop an Activity Timer.
- US-TIM-017 – Maintain Time-Tracking Session History.
- US-DSH-004 – View Updated Dashboard Information.
- US-INT-011 – Maintain Valid Relationships Between Application Modules.

**Related Non-Functional Requirements:**
- Performance and Reliability Requirements.
- Security Requirements.
- Availability Requirements.
- Backup and Recovery Requirements.
- Data Integrity Requirements.

## 6.16 Alternative and Exceptional Workflow Summary

The following table summarizes the alternative and exceptional workflows covered in this section.

| Workflow ID | Workflow Name | Main Application Areas |
|---|---|---|
| WF-ALT-001 | Registration Validation and Duplicate Account Handling | User & Account Management |
| WF-ALT-002 | Authentication and Password Recovery | User & Account Management |
| WF-ALT-003 | Account Deletion | User & Account Management |
| WF-ALT-004 | Invalid Record Creation and Validation | All Record-Management Modules |
| WF-ALT-005 | Record Update and Deletion | All Record-Management Modules |
| WF-ALT-006 | Habit Scheduling and Missed Occurrences | Task & Habit Management |
| WF-ALT-007 | Goal and Milestone Progress Exceptions | Goals & Planning |
| WF-ALT-008 | Interrupted and Manually Recorded Time Tracking | Time Management |
| WF-ALT-009 | Shopping Purchase and Expense Exceptions | Shopping and Money Management |
| WF-ALT-010 | Linked Record Changes and Deletion | Cross-Module Integration |
| WF-ALT-011 | Shared Profile Information Updates | User & Account Management, Health & Fitness |
| WF-ALT-012 | Dashboard Empty States and Module Selection | Dashboard & Overview |
| WF-ALT-013 | Session and Access Exceptions | User & Account Management, Security |
| WF-ALT-014 | Application Errors and Data Recovery | Application and System Operations |

### 6.17 Important Handling Principles

The following principles apply across all alternative and exceptional workflows:

1. **Data validation:** Invalid or incomplete information must not be accepted as a successful record operation.
2. **Data preservation:** Cancelling an operation must not unintentionally modify previously saved information.
3. **Data integrity:** Failed operations must not leave records or relationships in an inconsistent state.
4. **User confirmation:** Operations requiring explicit confirmation must not be completed without it.
5. **Relationship management:** Deleting a linked record must not automatically delete other independent records.
6. **User data isolation:** Users must not access private records belonging to other users.
7. **Session security:** Expired or invalid sessions must not provide access to protected resources.
8. **Recovery:** The application must support the approved interruption, backup, and recovery requirements.
9. **Clear feedback:** Users must receive appropriate feedback when an operation fails or cannot be completed.
10. **Independent functionality:** Application modules must remain independently usable when optional integrations are not used.

These workflows establish the expected application behaviour for alternative user actions and exceptional situations within the PersonalHub MVP.

# 7. User Story Prioritization

## 7.1 Purpose

This section defines the prioritization approach used to determine the importance of user stories within PersonalHub.

Prioritization helps the product and development teams identify which functionalities are essential, which provide additional value, and which can be considered for future releases.

The purpose is to:

- Identify essential functionalities required for PersonalHub.
- Establish implementation priorities across application modules.
- Support MVP development and release planning.
- Identify dependencies between user stories.
- Ensure that critical functionality, security, and data integrity requirements receive appropriate attention.
- Provide a consistent basis for reviewing and updating priorities.

Each user story is assigned a priority and a release scope classification.

## 7.2 Prioritization Method

PersonalHub uses three priority levels to classify user stories:

### 7.2.1 Must Have

**Definition:** Functionality that is essential for PersonalHub to deliver its core purpose and support its primary user activities.

Characteristics:

- Required for the basic operation of an application module.
- Supports essential user journeys.
- Addresses critical business or user requirements.
- May be necessary for another important functionality to operate correctly.
- Includes essential security, validation, and data integrity behaviour.

**Development Guidance:**

Must Have stories receive the highest implementation priority. The team should prioritize completing these stories before moving to lower-priority functionality, subject to dependencies and the approved release plan.

### 7.2.2 Should Have

**Definition:** Important functionality that improves the user experience or module capabilities but is not essential for the basic operation of the product.

Characteristics:

- Provides meaningful additional value.
- Improves usability or organization.
- Supports useful functionality beyond the minimum required experience.
- Can be implemented after essential functionality without preventing the core product from operating.

**Development Guidance:**

Should Have stories should be considered after Must Have functionality. Their implementation depends on available development capacity, dependencies, and release planning.

### 7.2.3 Could Have

**Definition:** Additional functionality that provides value but is not necessary for the core product experience.

Characteristics:

- Provides optional enhancements.
- May improve personalization or convenience.
- Can be postponed without affecting essential product functionality.
- May require additional development effort or supporting capabilities.

**Development Guidance:**

Could Have stories are generally considered for future releases after essential and important functionality has been addressed.

### 7.2.4 Priority Summary

| Priority | Meaning | Implementation Importance |
|---|---|---|
| Must Have | Essential functionality | Highest |
| Should Have | Important functionality | Medium |
| Could Have | Optional enhancement | Lower |

Priority indicates the relative importance of a user story. It does not independently determine which release will contain that story.

## 7.3 Release Scope Classification

In addition to priority, every user story is assigned a release scope.

PersonalHub uses the following scope classifications:

### 7.3.1 MVP

**Definition:** Functionality planned for inclusion in the Minimum Viable Product (MVP), representing the initial release of PersonalHub.

Characteristics:

- Supports the approved initial product scope.
- Provides the basic functionality of the seven core application modules.
- Includes the central dashboard and individual module overviews.
- Supports essential cross-module relationships.
- Provides the functionality needed for the primary user journeys.

**Release Guidance:**

MVP stories are planned for the initial release. Their implementation should follow the assigned priority and relevant dependencies.

### 7.3.2 Future

**Definition:** Functionality planned for consideration in later releases rather than the initial MVP.

Characteristics:

- Provides additional capabilities beyond the initial product scope.
- May introduce advanced customization, automation, analytics, or integrations.
- Is not required for the basic operation of the MVP.

**Release Guidance:**

Future stories should be considered during subsequent release planning based on user feedback, product direction, technical feasibility, and available resources.

### 7.3.3 Priority and Scope Are Separate

Priority and release scope represent two different decisions.

- **Priority** indicates how important a user story is.
- **Scope** indicates the release in which the functionality is planned.

For example:

| User Story | Priority | Scope | Explanation |
|---|---|---|---|
| Essential account registration | Must Have | MVP | Required for initial application access. |
| Account preference management | Should Have | MVP | Important functionality included in the initial release. |
| Advanced dashboard customization | Could Have | Future | Optional enhancement planned beyond MVP. |

A Should Have story can be included in the MVP, and a Must Have story can be assigned to a later release if the approved product or release plan changes.

Such changes must be reviewed and documented rather than assumed.

## 7.4 Prioritization Principles

The following principles guide the prioritization of PersonalHub user stories.

### 7.4.1 Business and User Value

Stories that directly support the main purpose of PersonalHub and solve important user problems receive higher priority.

Examples:

- Recording and reviewing financial transactions.
- Managing tasks and habits.
- Scheduling activities and tracking actual time.
- Recording personal goals and progress.

### 7.4.2 Essential Product Functionality

Functionalities required for a module to perform its primary purpose should receive higher priority.

For example, creating and viewing shopping lists and items are essential to Shopping Management, while advanced shopping analytics would be an enhancement.

### 7.4.3 Dependencies Between User Stories

Some stories depend on other functionalities.

For example:

- A user must be able to create a goal before managing its milestones.
- A task must exist before it can be linked to a goal or scheduled activity.
- A shopping purchase must be recorded before an associated expense can be created.
- Authentication and authorization must be established before users can securely access their private records.

Dependencies should be considered when planning implementation order.

### 7.4.4 Security and Data Integrity

Stories supporting the security, privacy, consistency, and reliability of user information must receive appropriate priority.

Examples:

- Protecting application access.
- Preventing unauthorized access to another user's records.
- Validating user input.
- Maintaining valid cross-module relationships.
- Maintaining shared profile information consistently.
- Preventing unintended duplicate financial expenses.

### 7.4.5 Cross-Module Integration

Integration functionality should be prioritized according to its importance to the approved user journeys.

For example:

- Linking existing tasks to goals or milestones.
- Linking tasks to scheduled activities.
- Creating financial expenses from confirmed shopping purchases.
- Maintaining shared profile information across relevant application sections.

These capabilities must preserve the independent functionality of the involved modules.

### 7.4.6 Implementation Feasibility

The team should consider technical complexity, supporting infrastructure, dependencies, and development effort during release planning.

However, implementation complexity alone should not automatically reduce the priority of a critical requirement.

If a high-priority story presents implementation challenges, the team should evaluate an appropriate solution rather than silently removing the requirement.

## 7.5 User Story Prioritization Summary

This section provides a consolidated view of user story priorities and release scope across PersonalHub.

### 7.5.1 Prioritization by Application Module

The following summary reflects the approved user stories, including the additional module customization story US-DSH-013.

| Application Module | Must Have | Should Have | Could Have | Total |
|---|---:|---:|---:|---:|
| User & Account Management | 13 | 1 | 0 | 14 |
| Money Management | 17 | 0 | 0 | 17 |
| Task & Habit Management | 23 | 0 | 0 | 23 |
| Time Management | 24 | 0 | 0 | 24 |
| Notes & Personal Information | 12 | 0 | 0 | 12 |
| Goals & Planning | 19 | 1 | 0 | 20 |
| Shopping Management | 12 | 0 | 0 | 12 |
| Health & Fitness | 24 | 0 | 0 | 24 |
| Dashboard & Overview | 13 | 0 | 0 | 13 |
| Cross-Module Integration | 12 | 0 | 0 | 12 |
| **Total** | **169** | **2** | **1** | **172** |

### 7.5.2 Priority Distribution

Based on the current user story set:

- Must Have: 169 stories.
- Should Have: 2 stories.
- Could Have: 0 stories.

The two Should Have stories are:

| User Story ID | User Story Title | Module |
|---|---|---|
| US-ACC-010 | Manage Account Preferences | User & Account Management |
| US-GOL-006 | Assign a Category to a Goal | Goals & Planning |

All remaining stories in the current set are classified as Must Have.

### 7.5.3 Release Scope Distribution

The currently documented user stories have the following release scope:

| Release Scope | Number of Stories | Description |
|---|---:|---|
| MVP | 171 | Stories currently included in the approved initial product scope. |
| Future | 1 | No separate Future-scope user stories have yet been added to the current story set. |
| **Total** | **172** | |

**Note:** The approved Requirements Documentation includes `DSH-FR-018`, covering advanced dashboard widget selection, rearrangement, and personalized layouts as a Could Have, Future requirement. This requirement still needs an explicitly mapped Future-scope user story in Section 4.9. It is therefore not included in the 171-story count above.

### 7.5.4 Overall Prioritization Summary

The current user story set is primarily focused on delivering the approved PersonalHub MVP.

The majority of stories are Must Have because the initial release includes basic functionality across all seven core modules, dashboard functionality, and the required cross-module integrations.

The two Should Have stories provide additional value within the MVP without being essential to the basic operation of the application.

Future enhancements should be documented separately and included in later release planning.

## 7.6 Prioritization and Release Planning Guidelines

The product and development teams should use the assigned priorities and release scope when preparing implementation plans.

The following guidelines apply:

1. **Start with essential functionality:** Must Have stories should receive the highest implementation attention.
2. **Respect dependencies:** A dependent story should not be implemented without considering the functionality it requires.
3. **Maintain module completeness:** Prioritize the stories needed to make each approved MVP module usable.
4. **Include important enhancements appropriately:** Should Have stories assigned to MVP should be considered during initial release planning.
5. **Defer optional enhancements:** Future-scope functionality should not displace essential MVP work without an approved scope decision.
6. **Preserve security and data integrity:** These requirements must be considered throughout implementation, not postponed as optional enhancements.
7. **Review cross-module dependencies:** Integration stories should be planned alongside the affected modules.
8. **Validate release readiness:** Before release, verify that the required stories and their acceptance criteria have been implemented and tested.

Priority does not replace implementation sequencing. The development team must also consider technical dependencies, architecture, and delivery constraints.

## 7.7 Prioritization Review and Change Management

User story priorities and release scope may change as the product evolves.

Changes may be required because of:

- New or updated business requirements.
- User feedback.
- Changes in product objectives.
- Technical feasibility findings.
- Security or data integrity considerations.
- Changes in MVP or future release scope.
- New dependencies between application functionalities.

The following rules apply when priorities or scope classifications change:

1. Review the reason for the proposed change.
2. Evaluate its effect on product functionality and existing user journeys.
3. Review affected dependencies and related requirements.
4. Obtain the appropriate product or stakeholder approval.
5. Update the priority or release scope of the affected user story.
6. Update related documentation and traceability references where necessary.
7. Preserve existing user story IDs.
8. Record the reason for significant prioritization or scope changes.

A change in priority does not require creating a new user story ID.

If a new functionality is introduced, a new user story should be created using the established ID format.

If a story is removed or retired, its ID must not be reused for another story.

### 7.7.1 Prioritization Ownership

The product owner or authorized product decision-maker is responsible for approving changes to user story priorities and release scope.

The business analyst supports this process by:

- Maintaining the user story documentation.
- Reviewing requirement dependencies.
- Identifying the impact of proposed changes.
- Maintaining traceability between requirements and user stories.
- Updating documentation after approved decisions.

The development team provides technical input regarding implementation complexity, feasibility, and dependencies.

## 7.8 Section Summary

This section establishes a consistent prioritization and release classification approach for PersonalHub.

The prioritization model uses:

- Must Have – Essential functionality.
- Should Have – Important functionality.
- Could Have – Optional enhancements.

The release scope model uses:

- MVP – Functionality planned for the initial release.
- Future – Functionality planned for subsequent releases.

Both classifications must be maintained for every user story.

The prioritization summary should be reviewed whenever user stories, requirements, or release scope change.

This ensures that development planning remains aligned with the approved product direction and that the team can focus on delivering essential PersonalHub functionality first.

# 8. User Story Traceability

## 8.1 Purpose

This section defines how PersonalHub user stories are connected to the approved functional requirements and how requirement coverage is maintained throughout the development lifecycle.

Traceability ensures that the functionality described in the Requirements Documentation is represented in the User Stories Documentation and can be followed through acceptance criteria, workflows, implementation, and testing.

The purpose is to:

- Maintain a clear relationship between functional requirements and user stories.
- Ensure that all approved functional requirements are represented.
- Identify missing, incomplete, or duplicated functionality.
- Support development and testing activities.
- Evaluate the impact of requirement changes.
- Maintain consistency across project documentation.
- Verify that implemented functionality satisfies the original requirements.

The detailed requirement-to-user-story mapping is maintained in the separate Requirement Traceability Matrix (RTM).

**Related Document:** `requirement-traceability-matrix.md`

## 8.2 Traceability Approach

PersonalHub follows a forward and backward traceability approach.

### 8.2.1 Forward Traceability

Forward traceability tracks requirements towards implementation and validation.

It helps answer:

- Which user stories implement a particular functional requirement?
- Which acceptance criteria verify the expected behaviour?
- Which workflows demonstrate how the functionality is used?
- Which test cases verify the implemented functionality?

Example:

A requirement to record income should be connected to the relevant user story, its acceptance criteria, and the test cases used to verify income recording.

### 8.2.2 Backward Traceability

Backward traceability tracks user stories and implementation activities back to their originating requirements.

It helps answer:

- Why does this user story exist?
- Which approved requirement justifies the functionality?
- Is the functionality within the agreed product scope?
- Does the implementation introduce functionality that was not approved?

Every user story should reference at least one relevant functional requirement unless an explicitly approved reason exists for introducing a supporting story.

### 8.2.3 Traceability Relationship

The following relationship represents the intended traceability flow:

```text
Functional Requirements
        |
        v
    User Stories
        |
        v
 Acceptance Criteria
        |
        v
     Workflows
        |
        v
    Test Cases
        |
        v
Implementation and Validation
```

**Note:** Workflows provide an end-to-end view of how multiple stories work together. They are not required to be a direct one-to-one link between every user story and test case.

A single requirement may be implemented through multiple user stories, and one user story may satisfy multiple related requirements.

## 8.3 Requirement and User Story ID Mapping

PersonalHub uses unique identifiers to maintain traceability between project documentation.

### 8.3.1 Functional Requirement IDs

Functional requirements use module-specific prefixes.

| Module | Requirement Prefix | Example |
|---|---|---|
| User & Account Management | USR-FR | USR-FR-001 |
| Money Management | FIN-FR | FIN-FR-001 |
| Task & Habit Management | THM-FR | THM-FR-001 |
| Time Management | TIM-FR | TIM-FR-001 |
| Notes & Personal Information | NOT-FR | NOT-FR-001 |
| Goals & Planning | GOL-FR | GOL-FR-001 |
| Shopping Management | SHP-FR | SHP-FR-001 |
| Health & Fitness | HLT-FR | HLT-FR-001 |
| Dashboard & Overview | DSH-FR | DSH-FR-001 |
| Cross-Module Integration | INT-FR | INT-FR-001 |

### 8.3.2 User Story IDs

User stories follow the established format:

`US-[MODULE]-[NUMBER]`

| Module | User Story Prefix | Example |
|---|---|---|
| User & Account Management | US-ACC | US-ACC-001 |
| Money Management | US-MON | US-MON-001 |
| Task & Habit Management | US-THM | US-THM-001 |
| Time Management | US-TIM | US-TIM-001 |
| Notes & Personal Information | US-NOT | US-NOT-001 |
| Goals & Planning | US-GOL | US-GOL-001 |
| Shopping Management | US-SHP | US-SHP-001 |
| Health & Fitness | US-HLT | US-HLT-001 |
| Dashboard & Overview | US-DSH | US-DSH-001 |
| Cross-Module Integration | US-INT | US-INT-001 |

### 8.3.3 Workflow IDs

Workflows use separate identifiers to distinguish normal user journeys from alternative and exceptional scenarios.

| Workflow Type | ID Format | Example |
|---|---|---|
| Normal Workflow | WF-[NUMBER] | WF-001 |
| Alternative or Exceptional Workflow | WF-ALT-[NUMBER] | WF-ALT-001 |

### 8.3.4 Identifier Management Rules

The following rules apply to all requirement, user story, and workflow identifiers:

1. Every item must have a unique identifier.
2. Existing identifiers must remain stable when descriptions or acceptance criteria are updated.
3. Retired identifiers must not be reused.
4. New items must follow the established naming conventions.
5. Cross-module stories must retain their appropriate module or integration prefix.
6. Requirement references must use the exact identifiers defined in the Requirements Documentation.
7. Changes to identifiers must be reviewed because they can affect related documentation and traceability records.

## 8.4 Requirements-to-User-Stories Traceability Matrix

### 8.4.1 Purpose of the Matrix

The Requirement Traceability Matrix (RTM) provides a consolidated mapping between approved functional requirements and their corresponding user stories.

It helps the team verify that requirements have been translated into appropriate user-facing functionality.

The detailed matrix is maintained separately at:

`docs/02-requirements/requirement-traceability-matrix.md`

### 8.4.2 Recommended Matrix Structure

The RTM should contain the following information:

| Column | Description |
|---|---|
| Requirement ID | Unique identifier of the functional requirement. |
| Requirement Description | Brief description of the required functionality. |
| User Story ID | Identifier of the user story implementing the requirement. |
| User Story Title | Title of the mapped user story. |
| Priority | Must Have, Should Have, or Could Have. |
| Scope | MVP or Future. |
| Acceptance Criteria Reference | Relevant acceptance criteria used to verify the story. |
| Test Case Reference | Related test case identifiers when available. |
| Implementation Status | Current implementation progress, maintained by the development team. |
| Testing Status | Current verification status, maintained by the QA team. |

### 8.4.3 Example Traceability Entries

The following examples demonstrate how requirements are mapped to user stories.

| Requirement ID | Requirement Description | User Story ID | User Story Title |
|---|---|---|---|
| USR-FR-001 | Register a new account | US-ACC-001 | Register a New PersonalHub Account |
| FIN-FR-001 | Record income transactions | US-MON-001 | Record Income |
| THM-FR-001 | Create tasks | US-THM-001 | Create a Task |
| TIM-FR-011 | Support activity timer controls | US-TIM-014 | Start, Pause, Resume, and Stop an Activity Timer |
| GOL-FR-020 | Link existing tasks to goals or milestones | US-GOL-020 | Link Existing Tasks to Goals or Milestones |
| SHP-FR-016 | Automatically update shopping list status | US-SHP-011 | Automatically Update Shopping List Status |
| HLT-FR-040 | Record body measurements | US-HLT-015 | Record Body Measurements |
| DSH-FR-017 | Support module-level customization | US-DSH-013 | Customize Individual Module Overviews |
| DSH-FR-018 | Support advanced dashboard customization | US-DSH-014 | Customize Dashboard Widgets and Layouts |
| INT-FR-009 | Require confirmation before creating an expense | US-INT-007 | Create a Money Management Expense from a Shopping Purchase |

These entries are illustrative. The complete RTM must contain all approved functional requirement IDs and their corresponding user story mappings.

### 8.4.4 Mapping Rules

The following rules apply when maintaining the RTM:

1. Every approved functional requirement must be mapped to at least one user story.
2. Every user story must reference its relevant functional requirements.
3. A functional requirement can map to multiple user stories.
4. A user story can map to multiple functional requirements.
5. Cross-module requirements must be mapped to the appropriate module or integration stories.
6. Priority and release scope must remain consistent with the approved user story.
7. When a requirement changes, its affected user story mappings must be reviewed.
8. When a new requirement is approved, its user story mapping must be added to the RTM.

## 8.5 User Story Coverage

User story coverage is used to verify that approved functional requirements have been translated into user stories and that the stories collectively address the expected product functionality.

### 8.5.1 Functional Requirement Coverage

The team must verify that:

- Every approved functional requirement has at least one corresponding user story.
- Each user story references valid requirement identifiers.
- No approved requirement is unintentionally omitted.
- Cross-module requirements are represented in the relevant integration stories.
- Requirements classified as Future are also represented when they are part of the approved product requirements.

### 8.5.2 Acceptance Criteria Coverage

Each user story must contain acceptance criteria that describe how its expected functionality will be verified.

The team should verify that:

- Acceptance criteria cover the important expected behaviours.
- Required input validation is addressed.
- Relevant alternative and exceptional situations are considered.
- Expected system outcomes are clear and testable.
- Criteria are consistent with the originating functional requirements.
- No acceptance criterion contradicts the approved product scope.

### 8.5.3 Workflow Coverage

Normal and alternative workflows should be reviewed to ensure that they represent the intended interactions between user stories.

The team should verify that:

- Primary user journeys are covered by normal workflows.
- Important alternative and exceptional scenarios are documented.
- Relevant cross-module interactions are represented.
- Workflow outcomes are consistent with user story acceptance criteria.
- Workflow references point to valid user story identifiers.

### 8.5.4 Missing and Duplicate Functionality

During coverage reviews, the team should identify:

**Missing functionality:**

- An approved requirement without a corresponding user story.
- A user story without sufficient acceptance criteria.
- A requirement whose important behaviour is not represented by any acceptance criterion.
- A cross-module interaction without an appropriate story or workflow.

**Duplicate or overlapping functionality:**

- Multiple stories describing the same user outcome without a valid reason.
- Stories that implement overlapping functionality inconsistently.
- Different stories that conflict in their expected behaviour.

When overlap is identified, the team should review whether the stories should remain separate, be consolidated, or have their responsibilities clarified.

Existing identifiers must be preserved according to the established ID management rules.

### 8.5.5 Coverage Verification

Coverage should be reviewed at relevant project milestones, including:

- Requirements review and approval.
- User story review and approval.
- Development planning.
- Implementation completion.
- Test planning and execution.
- Release readiness review.

A requirement should not be considered fully verified merely because a user story exists. Its acceptance criteria must also be satisfied through the appropriate implementation and testing activities.

## 8.6 Traceability with Workflows and Test Cases

Traceability extends beyond the relationship between functional requirements and user stories.

It also connects user stories to workflows and test cases.

### 8.6.1 User Stories and Normal Workflows

Normal workflows describe how users achieve their goals by combining multiple user stories.

For example:

**WF-006 – Income and Expense Management**

This workflow connects multiple Money Management stories, including:

- US-MON-001 – Record Income.
- US-MON-002 – Assign an Income Category.
- US-MON-006 – Record Expenses.
- US-MON-007 – Assign an Expense Category.
- US-MON-013 – View Total Income for a Selected Period.
- US-MON-014 – View Total Expenses for a Selected Period.
- US-MON-015 – View the Difference Between Income and Expenses.

This relationship helps the team understand how individual functionalities contribute to a complete user journey.

### 8.6.2 User Stories and Alternative Workflows

Alternative and exceptional workflows describe how the application should behave when the normal journey is interrupted or an unexpected situation occurs.

For example:

**WF-ALT-009 – Shopping Purchase and Expense Exceptions**

This workflow connects Shopping Management and Money Management stories, including:

- US-SHP-010 – Track Item Purchase Status.
- US-MON-006 – Record Expenses.
- US-INT-007 – Create a Money Management Expense from a Shopping Purchase.
- US-INT-008 – Review Shopping Purchase and Expense Relationships.
- US-INT-009 – Prevent Duplicate Expenses from Shopping Purchases.

### 8.6.3 User Stories and Test Cases

Test cases are created using user story acceptance criteria and relevant workflow scenarios.

Each test case should reference the user story or stories it verifies.

The test case documentation should maintain the following information where applicable:

- Test Case ID.
- Test Case Title.
- Related User Story ID.
- Related Functional Requirement ID.
- Preconditions.
- Test Steps.
- Test Data.
- Expected Result.
- Actual Result.
- Execution Status.

Test cases should cover:

1. Normal successful behaviour.
2. Input validation.
3. Alternative user actions.
4. Exceptional situations.
5. Relevant cross-module interactions.
6. Security and data integrity behaviour.

The detailed test case format and execution process can be maintained in the project's QA documentation.

## 8.7 Change Impact Analysis

When an approved functional requirement changes, the team must identify the effect of that change on related documentation and project activities.

Change impact analysis helps prevent inconsistencies between requirements, user stories, workflows, implementation, and test cases.

### 8.7.1 Change Impact Analysis Process

The following process should be followed:

1. Identify the changed requirement and its identifier.
2. Review the corresponding entries in the RTM.
3. Identify the affected user stories.
4. Review the acceptance criteria of those stories.
5. Identify affected normal and alternative workflows.
6. Identify existing test cases that may require updates.
7. Review dependencies and cross-module relationships.
8. Evaluate the effect on implementation and release scope.
9. Obtain the required approval.
10. Update the relevant documentation and traceability references.

### 8.7.2 Example of Change Impact Analysis

Consider a change to the requirement for shopping purchase tracking.

If the actual purchase price becomes mandatory when marking an item as Purchased, the team should review:

| Affected Item | Potential Impact |
|---|---|
| Functional Requirement | SHP-FR-013 – Actual purchase price. |
| User Stories | US-SHP-006, US-SHP-007, US-SHP-008, US-SHP-010. |
| Integration Stories | US-INT-007, US-INT-008, US-INT-009. |
| Normal Workflows | WF-007 and WF-008. |
| Alternative Workflows | WF-ALT-009. |
| Test Cases | Purchase tracking, missing price validation, and expense creation scenarios. |

The team should review these related items before implementing the change.

### 8.7.3 Change Management Rules

- Requirement changes must be reviewed before related documentation is updated.
- Existing requirement and user story identifiers should remain stable when their descriptions or acceptance criteria change.
- New functionality must receive new identifiers.
- Retired identifiers must not be reused.
- The RTM must reflect approved changes.
- Affected workflows and test cases must be reviewed.
- Changes affecting MVP or Future scope must be approved and documented.

## 8.8 Traceability Maintenance and Review

Traceability is a continuous project activity and must be maintained throughout the product development lifecycle.

### 8.8.1 Responsibilities

| Role | Responsibilities |
|---|---|
| Product Owner / Authorized Product Decision-Maker | Approves product requirements, priority changes, and release scope decisions. |
| Business Analyst | Maintains requirement-to-user-story traceability, reviews coverage, and updates related documentation. |
| Development Team | Implements approved user stories and provides implementation status and technical feedback. |
| QA Team | Creates and maintains test cases, verifies acceptance criteria, and reports testing results. |
| Administrator / Operational Team | Supports authorized operational activities, including relevant system maintenance and recovery responsibilities. |

### 8.8.2 Review Activities

Traceability should be reviewed:

- When functional requirements are approved or changed.
- When new user stories are introduced.
- When acceptance criteria are modified.
- Before development begins on a planned feature.
- During test planning.
- During implementation and testing reviews.
- Before an MVP or subsequent release.

### 8.8.3 Documentation Maintenance

The following documents should remain aligned:

| Document | Traceability Responsibility |
|---|---|
| Product Overview | Defines product direction, modules, and approved product scope. |
| Requirements Documentation | Defines approved functional and non-functional requirements. |
| User Stories Documentation | Describes user-facing functionality and acceptance criteria. |
| Requirement Traceability Matrix | Maps requirements to user stories and relevant verification references. |
| QA / Test Case Documentation | Defines how expected functionality is verified. |

Any approved change affecting one document should be reviewed for its impact on the others.

## 8.9 Traceability Summary

The PersonalHub traceability approach ensures that approved requirements can be followed through user stories, acceptance criteria, workflows, and test cases.

The main principles are:

1. Every approved functional requirement must be represented by appropriate user stories.
2. Every user story must reference its relevant functional requirements.
3. Acceptance criteria must provide testable expected behaviour.
4. Normal and alternative workflows must remain consistent with the related user stories.
5. Test cases must verify the relevant acceptance criteria and scenarios.
6. Changes must be evaluated for their impact on related documentation.
7. Existing identifiers must remain stable and retired identifiers must not be reused.
8. The RTM must be maintained as the central reference for requirement coverage.

Maintaining traceability helps PersonalHub achieve requirement completeness, reduce inconsistencies, support development and QA activities, and ensure that the delivered application remains aligned with the approved product requirements.