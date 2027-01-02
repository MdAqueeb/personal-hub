
# 4.6 Goals & Planning

## 4.6.1 Overview

The Goals & Planning module allows registered users to create and manage personal goals, define milestones, track progress, monitor goal statuses, and review their achievements over time.

The module also allows users to link existing tasks to goals or milestones so that their daily activities can contribute to larger objectives.

### Feature Groups

1. Goal Management
2. Milestone Management
3. Goal Progress Tracking
4. Goal Overview and Review
5. Task and Goal Integration

---

## 4.6.2 Goal Management

### US-GOL-001: Create a Personal Goal

| Field | Details |
|---|---|
| User Story ID | US-GOL-001 |
| Title | Create a Personal Goal |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-001 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Authenticated user |

**User Story**

As a registered user,  
I want to create personal goals,  
So that I can define objectives I want to achieve in my personal or professional life.

**Acceptance Criteria**

```gherkin id="gol001"
Scenario: Successfully create a goal
Given the user is authenticated
And the user is on the goal creation interface
When the user enters valid goal information
And saves the goal
Then the system shall create the goal
And display the saved goal

Scenario: Create a goal with missing required information
Given the user is creating a goal
When the user submits the goal without required information
Then the system shall prevent saving
And display appropriate validation messages

Scenario: Cancel goal creation
Given the user is entering new goal information
When the user cancels without saving
Then the system shall not create the goal
```

### US-GOL-002: View Personal Goals

| Field | Details |
|---|---|
| User Story ID | US-GOL-002 |
| Title | View Personal Goals |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-002 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-001 |

**User Story**

As a registered user,  
I want to view my personal goals,  
So that I can review the objectives I have created and monitor their current status.

**Acceptance Criteria**

```gherkin id="gol002"
Scenario: View existing goals
Given the user has created personal goals
When the user opens the goals section
Then the system shall display the user's saved goals
And show their relevant goal information and status

Scenario: View an individual goal
Given the user has existing goals
When the user selects a goal
Then the system shall display the selected goal's information

Scenario: No goals are available
Given the user has not created any goals
When the user opens the goals section
Then the system shall display an appropriate empty state

Scenario: Attempt to view another user's goal
Given the user is authenticated
When the user attempts to access another user's goal
Then the system shall deny access
And shall not expose the other user's goal information
```

### US-GOL-003: Edit Goal Information

| Field | Details |
|---|---|
| User Story ID | US-GOL-003 |
| Title | Edit Goal Information |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-003 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-001 |

**User Story**

As a registered user,  
I want to edit my existing goals,  
So that I can update goal information when my objectives or plans change.

**Acceptance Criteria**

```gherkin id="gol003"
Scenario: Successfully edit a goal
Given the user has an existing goal
When the user updates its information
And saves the changes
Then the system shall save the updated information
And display the updated goal

Scenario: Submit invalid goal information
Given the user is editing a goal
When the user submits invalid or incomplete required information
Then the system shall reject the changes
And display appropriate validation messages

Scenario: Cancel goal editing
Given the user has modified an existing goal
When the user cancels without saving
Then the system shall preserve the previously saved goal information
```

### US-GOL-004: Delete a Goal

| Field | Details |
|---|---|
| User Story ID | US-GOL-004 |
| Title | Delete a Goal |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-004 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-001 |

**User Story**

As a registered user,  
I want to delete goals that I no longer need,  
So that I can keep my goal list organized.

**Acceptance Criteria**

```gherkin id="gol004"
Scenario: Successfully delete a goal
Given the user has an existing goal
When the user selects the delete option
And confirms the deletion if confirmation is requested
Then the system shall delete the selected goal
And remove it from the goals section

Scenario: Cancel goal deletion
Given the user has selected a goal for deletion
When the user cancels the deletion
Then the system shall retain the selected goal

Scenario: Delete a goal containing milestones
Given the user has a goal containing milestones
When the user deletes the goal
And confirms the deletion
Then the system shall handle its associated milestones according to the goal deletion rules
And shall not unintentionally delete unrelated records
```

### US-GOL-005: Set Goal Start and Target Dates

| Field | Details |
|---|---|
| User Story ID | US-GOL-005 |
| Title | Set Goal Start and Target Dates |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-005 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-001 |

**User Story**

As a registered user,  
I want to assign start and target dates to my goals,  
So that I can define when I plan to begin and achieve each goal.

**Acceptance Criteria**

```gherkin id="gol005"
Scenario: Assign start and target dates
Given the user is creating or editing a goal
When the user selects valid start and target dates
And saves the goal
Then the system shall save both dates

Scenario: Update goal dates
Given the user has an existing goal
When the user changes its start date or target date
And saves the changes
Then the system shall update the goal dates

Scenario: Select an invalid date range
Given the user is creating or editing a goal
When the user selects a target date earlier than the start date
Then the system shall reject the invalid date range
And display an appropriate validation message
```

### US-GOL-006: Assign a Category to a Goal

| Field | Details |
|---|---|
| User Story ID | US-GOL-006 |
| Title | Assign a Category to a Goal |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-006 |
| Priority | Should Have |
| Scope | MVP |
| Dependencies | US-GOL-001 |

**User Story**

As a registered user,  
I want to assign a category to my goals,  
So that I can organize goals according to their purpose or area of life.

**Acceptance Criteria**

```gherkin id="gol006"
Scenario: Assign a category to a goal
Given the user is creating or editing a goal
When the user selects an available category
And saves the goal
Then the system shall associate the selected category with the goal

Scenario: View categorized goals
Given the user has goals assigned to different categories
When the user views their goals
Then the system shall display the associated category for each goal

Scenario: Create a goal without assigning a category
Given the user is creating a goal
When the user does not select a category
And the required goal information is valid
Then the system shall allow the goal to be saved without a category
```

### US-GOL-007: Update Goal Status

| Field | Details |
|---|---|
| User Story ID | US-GOL-007 |
| Title | Update Goal Status |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-007 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-001 |

**User Story**

As a registered user,  
I want to update the status of my goals,  
So that I can reflect the current state of each objective.

**Acceptance Criteria**

```gherkin id="gol007"
Scenario: Update goal status
Given the user has an existing goal
When the user selects a new valid goal status
And saves the changes
Then the system shall update the goal status

Scenario: Use the supported goal statuses
Given the user is updating a goal
When the user opens the status selection interface
Then the system shall provide the following statuses:
| Status |
| Not Started |
| In Progress |
| Paused |
| Completed |
| Cancelled |

Scenario: Update a completed goal
Given the user has a goal with Completed status
When the user changes its status to another supported status
And saves the changes
Then the system shall update the goal status accordingly
```

---

## 4.6.3 Milestone Management

### US-GOL-008: Create Goal Milestones

| Field | Details |
|---|---|
| User Story ID | US-GOL-008 |
| Title | Create Goal Milestones |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-008 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-001 |

**User Story**

As a registered user,  
I want to create milestones under my goals,  
So that I can divide larger objectives into smaller achievements.

**Acceptance Criteria**

```gherkin id="gol008"
Scenario: Successfully create a milestone
Given the user has an existing goal
When the user enters valid milestone information
And saves the milestone under that goal
Then the system shall create the milestone
And associate it with the selected goal

Scenario: Create multiple milestones
Given the user has an existing goal
When the user creates multiple milestones
Then the system shall maintain each milestone under the selected goal

Scenario: Create a milestone without a valid goal
Given the user is creating a milestone
When the selected goal does not exist or is not accessible
Then the system shall prevent milestone creation
And display an appropriate message

Scenario: Submit incomplete milestone information
Given the user is creating a milestone
When the user submits missing required information
Then the system shall prevent saving
And display appropriate validation messages
```

### US-GOL-009: View Goal Milestones

| Field | Details |
|---|---|
| User Story ID | US-GOL-009 |
| Title | View Goal Milestones |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-009 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-008 |

**User Story**

As a registered user,  
I want to view milestones associated with my goals,  
So that I can review the smaller achievements required to complete each goal.

**Acceptance Criteria**

```gherkin id="gol009"
Scenario: View milestones under a goal
Given the user has a goal containing milestones
When the user opens the selected goal
Then the system shall display its associated milestones

Scenario: View milestone status
Given the user has milestones under a goal
When the user views the milestones
Then the system shall display their current completion statuses

Scenario: View a goal without milestones
Given the user has a goal without milestones
When the user opens the goal
Then the system shall display an appropriate empty state
And allow the user to create milestones
```

### US-GOL-010: Edit Goal Milestones

| Field | Details |
|---|---|
| User Story ID | US-GOL-010 |
| Title | Edit Goal Milestones |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-010 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-008 |

**User Story**

As a registered user,  
I want to edit my goal milestones,  
So that I can update milestone information when my plans change.

**Acceptance Criteria**

```gherkin id="gol010"
Scenario: Successfully edit a milestone
Given the user has an existing milestone
When the user updates its information
And saves the changes
Then the system shall save the updated milestone information

Scenario: Submit invalid milestone information
Given the user is editing a milestone
When the user submits invalid or incomplete required information
Then the system shall reject the changes
And display appropriate validation messages

Scenario: Cancel milestone editing
Given the user has modified an existing milestone
When the user cancels without saving
Then the system shall preserve the previously saved milestone information
```

### US-GOL-011: Delete Goal Milestones

| Field | Details |
|---|---|
| User Story ID | US-GOL-011 |
| Title | Delete Goal Milestones |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-011 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-008 |

**User Story**

As a registered user,  
I want to delete milestones that are no longer relevant,  
So that I can keep my goal plans organized.

**Acceptance Criteria**

```gherkin id="gol011"
Scenario: Successfully delete a milestone
Given the user has an existing milestone
When the user selects the delete option
And confirms the deletion if confirmation is requested
Then the system shall delete the selected milestone
And remove it from the associated goal

Scenario: Cancel milestone deletion
Given the user has selected a milestone for deletion
When the user cancels the deletion
Then the system shall retain the selected milestone

Scenario: Recalculate milestone-based progress after deletion
Given the goal uses milestone-based progress
And the user has deleted a milestone
When the goal progress is recalculated
Then the system shall calculate progress using the remaining milestones
```

### US-GOL-012: Update Milestone Completion Status

| Field | Details |
|---|---|
| User Story ID | US-GOL-012 |
| Title | Update Milestone Completion Status |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-012 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-008 |

**User Story**

As a registered user,  
I want to update the completion status of my milestones,  
So that I can track which parts of my goals have been achieved.

**Acceptance Criteria**

```gherkin id="gol012"
Scenario: Mark a milestone as completed
Given the user has an existing incomplete milestone
When the user updates its status to Completed
Then the system shall save the updated milestone status

Scenario: Change a completed milestone status
Given the user has a completed milestone
When the user changes its status to incomplete
Then the system shall update the milestone status

Scenario: Update milestone status within a goal
Given the user has multiple milestones under a goal
When the user updates one milestone's completion status
Then the system shall update only the selected milestone
And preserve the other milestone statuses
```

---

## 4.6.4 Goal Progress Tracking

### US-GOL-013: Manually Record or Update Goal Progress

| Field | Details |
|---|---|
| User Story ID | US-GOL-013 |
| Title | Manually Record or Update Goal Progress |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-013 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-001 |

**User Story**

As a registered user,  
I want to manually record or update the progress percentage of my goals,  
So that I can reflect my achievements even when they are not represented by milestones.

**Acceptance Criteria**

```gherkin id="gol013"
Scenario: Manually update goal progress
Given the user has an existing goal
When the user enters a valid progress percentage between 0 and 100
And saves the update
Then the system shall save the manually entered progress

Scenario: Record zero progress
Given the user has an existing goal
When the user records 0 percent progress
Then the system shall accept the value as valid progress

Scenario: Record complete progress
Given the user has an existing goal
When the user records 100 percent progress
Then the system shall accept the value as valid progress

Scenario: Submit an invalid progress percentage
Given the user is updating goal progress
When the user enters a value below 0 or above 100
Then the system shall reject the value
And display an appropriate validation message
```

### US-GOL-014: View Current Goal Progress

| Field | Details |
|---|---|
| User Story ID | US-GOL-014 |
| Title | View Current Goal Progress |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-014 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-013, US-GOL-016 |

**User Story**

As a registered user,  
I want to view the current progress of my goals,  
So that I can understand how much progress I have made toward achieving each objective.

**Acceptance Criteria**

```gherkin id="gol014"
Scenario: View manually recorded goal progress
Given the user has a goal with manually recorded progress
When the user views the goal
Then the system shall display the latest saved progress percentage

Scenario: View milestone-based goal progress
Given the user has a goal using milestone-based progress
When the user views the goal
Then the system shall display the calculated progress percentage

Scenario: View goal progress before any progress is recorded
Given the user has a goal without recorded progress
And the goal has no completed milestones
When the user views the goal
Then the system shall display the applicable initial progress value
```

### US-GOL-015: Maintain Goal Progress History

| Field | Details |
|---|---|
| User Story ID | US-GOL-015 |
| Title | Maintain Goal Progress History |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-015 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-013, US-GOL-016 |

**User Story**

As a registered user,  
I want the system to maintain my goal progress history,  
So that I can preserve previous progress records and understand how my goals have developed over time.

**Acceptance Criteria**

```gherkin id="gol015"
Scenario: Maintain manually updated progress history
Given the user has an existing goal
When the user saves a new manual progress update
Then the system shall maintain the progress update in the goal's history

Scenario: Maintain milestone-based progress changes
Given the user has a goal using milestone-based progress
When milestone completion changes its calculated progress
Then the system shall maintain the resulting progress history

Scenario: Preserve previous progress records
Given the user has multiple saved progress records
When a new progress record is created
Then the system shall preserve previous progress records
And maintain the new record in the history
```

### US-GOL-016: Calculate Goal Progress Using Milestones or Manual Updates

| Field | Details |
|---|---|
| User Story ID | US-GOL-016 |
| Title | Calculate Goal Progress Using Milestones or Manual Updates |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-016 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-008, US-GOL-012, US-GOL-013 |

**User Story**

As a registered user,  
I want goal progress to be calculated using completed milestones or my manual progress updates,  
So that I can track goal completion using a suitable progress method.

**Acceptance Criteria**

```gherkin id="gol016"
Scenario: Calculate progress using completed milestones
Given the user has a goal with multiple milestones
And the goal uses milestone-based progress
When the system calculates goal progress
Then the system shall calculate progress using:
Completed milestones divided by total milestones multiplied by 100

Scenario: Calculate equal-weight milestone progress
Given the user has a goal with 4 milestones
And 2 milestones are completed
When the system calculates goal progress
Then the system shall display 50 percent progress

Scenario: Update milestone-based progress after completion
Given the goal uses milestone-based progress
When a milestone is marked as Completed
Then the system shall recalculate the goal progress

Scenario: Update milestone-based progress after reopening a milestone
Given the goal uses milestone-based progress
And a completed milestone is changed to incomplete
When the system recalculates goal progress
Then the system shall reflect the updated completed milestone count

Scenario: Use manually recorded progress
Given the user has selected manual progress tracking
When the user saves a valid progress percentage
Then the system shall use the manually entered percentage as the goal's current progress

Scenario: No milestones are available for milestone-based calculation
Given the goal uses milestone-based progress
And the goal has no milestones
When the system attempts to calculate progress
Then the system shall not divide by zero
And shall display an appropriate initial or unavailable progress value
```

---

## 4.6.5 Goal Overview and Review

### US-GOL-017: View an Overview of Goals by Status

| Field | Details |
|---|---|
| User Story ID | US-GOL-017 |
| Title | View an Overview of Goals by Status |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-017 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-001, US-GOL-007 |

**User Story**

As a registered user,  
I want to view an overview of my goals by their statuses,  
So that I can understand which goals are active, completed, or paused.

**Acceptance Criteria**

```gherkin id="gol017"
Scenario: View goals by status
Given the user has goals with different statuses
When the user opens the goal overview
Then the system shall display goals according to their statuses

Scenario: View active goals
Given the user has goals that are Not Started or In Progress
When the user views the goal overview
Then the system shall include those goals in the applicable status groups

Scenario: View completed and paused goals
Given the user has completed or paused goals
When the user views the goal overview
Then the system shall display those goals under their respective statuses

Scenario: No goals exist
Given the user has not created any goals
When the user opens the goal overview
Then the system shall display an appropriate empty state
```

### US-GOL-018: Review Goal Progress History

| Field | Details |
|---|---|
| User Story ID | US-GOL-018 |
| Title | Review Goal Progress History |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-018 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-015 |

**User Story**

As a registered user,  
I want to review the progress history of my goals,  
So that I can understand how my progress has changed over time.

**Acceptance Criteria**

```gherkin id="gol018"
Scenario: View goal progress history
Given the user has an existing goal with progress history
When the user opens the goal's progress history
Then the system shall display the available progress records

Scenario: Review changes in progress
Given the user has multiple progress records
When the user reviews the progress history
Then the system shall display the recorded progress values in chronological order

Scenario: No progress history is available
Given the user has a goal without previous progress updates
When the user opens its progress history
Then the system shall display an appropriate empty state
```

### US-GOL-019: Identify Goals That Have Passed Their Target Dates

| Field | Details |
|---|---|
| User Story ID | US-GOL-019 |
| Title | Identify Goals That Have Passed Their Target Dates |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-019 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-GOL-005, US-GOL-007 |

**User Story**

As a registered user,  
I want to identify goals whose target dates have passed without completion,  
So that I can review overdue objectives and decide what action to take.

**Acceptance Criteria**

```gherkin id="gol019"
Scenario: Identify a goal past its target date
Given the user has a goal with a target date earlier than the current date
And its status is not Completed or Cancelled
When the user views the goal overview
Then the system shall identify the goal as past-target

Scenario: Do not identify a completed goal as overdue
Given the user has a goal with a target date earlier than the current date
And its status is Completed
When the user views the goal overview
Then the system shall not identify the goal as overdue

Scenario: Do not identify a cancelled goal as overdue
Given the user has a goal with a target date earlier than the current date
And its status is Cancelled
When the user views the goal overview
Then the system shall not identify the goal as an active overdue goal

Scenario: Goal target date has not passed
Given the user has a goal with a target date equal to or later than the current date
When the user views the goal overview
Then the system shall not identify the goal as past-target
```

---

## 4.6.6 Task and Goal Integration

### US-GOL-020: Link Existing Tasks to Goals or Milestones

| Field | Details |
|---|---|
| User Story ID | US-GOL-020 |
| Title | Link Existing Tasks to Goals or Milestones |
| Module | Goals & Planning |
| Related Requirements | GOL-FR-020, INT-FR-001, INT-FR-002, INT-FR-003, INT-FR-014, INT-FR-016, INT-FR-017 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Task & Habit Management, US-GOL-001, US-GOL-008 |

**User Story**

As a registered user,  
I want to link my existing tasks to goals or milestones,  
So that I can connect my daily activities with my larger objectives.

**Acceptance Criteria**

```gherkin id="gol020"
Scenario: Link an existing task to a goal
Given the user has an existing task
And the user has an existing goal
When the user links the task to the goal
Then the system shall create the relationship between the task and goal

Scenario: Link an existing task to a milestone
Given the user has an existing task
And the user has a milestone under a goal
When the user links the task to the milestone
Then the system shall create the relationship between the task and milestone

Scenario: Navigate between linked records
Given a task is linked to a goal or milestone
When the user opens the linked relationship
Then the system shall allow navigation between the relevant records

Scenario: Update a linked task
Given a task is linked to a goal or milestone
When the user updates the task information
Then the system shall preserve the valid relationship

Scenario: Complete a linked task
Given a task is linked to a goal or milestone
When the user marks the task as completed
Then the system shall update the task completion status
And shall not automatically mark the linked goal or milestone as completed

Scenario: Delete a linked task
Given a task is linked to a goal or milestone
When the user deletes the task
Then the system shall remove the relevant relationship
And shall preserve the associated goal or milestone

Scenario: Delete a linked goal or milestone
Given a task is linked to a goal or milestone
When the user deletes the goal or milestone
Then the system shall remove the relevant relationship
And shall preserve the existing task
```

---

## 4.6.7 User Story Summary

| User Story ID | Title | Priority | Scope |
|---|---|---|---|
| US-GOL-001 | Create a Personal Goal | Must Have | MVP |
| US-GOL-002 | View Personal Goals | Must Have | MVP |
| US-GOL-003 | Edit Goal Information | Must Have | MVP |
| US-GOL-004 | Delete a Goal | Must Have | MVP |
| US-GOL-005 | Set Goal Start and Target Dates | Must Have | MVP |
| US-GOL-006 | Assign a Category to a Goal | Should Have | MVP |
| US-GOL-007 | Update Goal Status | Must Have | MVP |
| US-GOL-008 | Create Goal Milestones | Must Have | MVP |
| US-GOL-009 | View Goal Milestones | Must Have | MVP |
| US-GOL-010 | Edit Goal Milestones | Must Have | MVP |
| US-GOL-011 | Delete Goal Milestones | Must Have | MVP |
| US-GOL-012 | Update Milestone Completion Status | Must Have | MVP |
| US-GOL-013 | Manually Record or Update Goal Progress | Must Have | MVP |
| US-GOL-014 | View Current Goal Progress | Must Have | MVP |
| US-GOL-015 | Maintain Goal Progress History | Must Have | MVP |
| US-GOL-016 | Calculate Goal Progress Using Milestones or Manual Updates | Must Have | MVP |
| US-GOL-017 | View an Overview of Goals by Status | Must Have | MVP |
| US-GOL-018 | Review Goal Progress History | Must Have | MVP |
| US-GOL-019 | Identify Goals That Have Passed Their Target Dates | Must Have | MVP |
| US-GOL-020 | Link Existing Tasks to Goals or Milestones | Must Have | MVP |

**Total User Stories:** 20

**Priority Distribution:**
- Must Have: 19
- Should Have: 1
- Could Have: 0

**Scope Distribution:**
- MVP: 20
- Future: 0

---

## 4.6.8 Module-Level Notes

1. Goals and milestones must be maintained as separate records.
2. Each milestone must belong to an existing goal.
3. Goals must support the statuses Not Started, In Progress, Paused, Completed, and Cancelled.
4. Users must be able to assign start and target dates to goals.
5. Goal categories are Should Have but remain within MVP scope.
6. Goal progress must support milestone-based and manual progress tracking.
7. Milestone-based progress must use equal weighting for all milestones.
8. Milestone-based progress must be calculated using completed milestones divided by total milestones, multiplied by 100.
9. Manual progress must support valid percentage values from 0 to 100.
10. The selected progress method must determine the current displayed progress. The system must not combine manual and milestone-based percentages without an explicitly defined rule.
11. Progress changes must be maintained in progress history.
12. When milestone completion changes, milestone-based progress must be recalculated.
13. A goal with no milestones must not produce a division-by-zero error during progress calculation.
14. Goals whose target dates have passed and whose statuses are neither Completed nor Cancelled must be identifiable as past-target goals.
15. Existing tasks must be linked rather than duplicated when connecting tasks to goals or milestones.
16. Task completion must remain independent of goal and milestone completion status.
17. Deleting a goal or milestone must not unintentionally delete linked tasks.
18. Deleting a linked task must not unintentionally delete its associated goal or milestone.
19. Advanced weighted milestones, predictive progress calculations, AI goal recommendations, and automatic goal planning are outside the MVP scope.

**End of Section 4.6 – Goals & Planning**
