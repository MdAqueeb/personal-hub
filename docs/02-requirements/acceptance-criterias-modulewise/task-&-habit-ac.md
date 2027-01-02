## 3.3 Task & Habit Management

### 3.3.1 Module Overview

The Task & Habit Management module allows registered users to manage their personal tasks and establish habits that they want to perform regularly.

The task management functionality supports creating, viewing, editing, deleting, categorizing, prioritizing, and tracking tasks.

The habit management functionality supports creating habits, configuring their frequency and duration, scheduling occurrences, recording daily completion, maintaining history, and reviewing progress.

The acceptance criteria cover:

- Creating, viewing, editing, and deleting tasks.
- Assigning task priorities and due dates.
- Updating task completion status.
- Organizing tasks using categories.
- Creating and managing habits.
- Configuring daily and selected-weekday frequencies.
- Setting habit start dates and optional end dates.
- Generating scheduled habit occurrences.
- Recording daily habit completion.
- Maintaining and reviewing habit completion history.
- Calculating habit completion rates.
- Tracking task completion and habit progress.
- Distinguishing completed, missed, and upcoming habit occurrences.

### 3.3.2 US-THM-001 – Create Task

**User Story:** As a registered user, I want to create a task so that I can record activities that I need to complete.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-001 – Successfully Create a Task

**Scenario:** User creates a task using valid information.

**Preconditions:**
- User is authenticated.
- Task Management is available.

**Acceptance Criteria:**

```gherkin
Given the user is accessing Task Management
When the user enters valid task information
And submits the task
Then the system validates the submitted information
And saves the task successfully
And makes the task available in the task list
```

**Expected Result:** The task is created and available for review.

#### AC-THM-002 – Prevent Task Creation with Missing Required Information

**Scenario:** User attempts to create a task without required information.

**Acceptance Criteria:**

```gherkin
Given the user is creating a task
When the user leaves one or more required fields empty
And attempts to save the task
Then the system prevents the task from being saved
And identifies the missing required information
```

**Expected Result:** Incomplete tasks cannot be saved.

#### AC-THM-003 – Preserve Task Information During Creation

**Scenario:** User creates a task with optional information.

**Acceptance Criteria:**

```gherkin
Given the user is creating a task
When the user provides valid required and optional information
And saves the task
Then the system stores the submitted information correctly
And displays the saved information when the task is viewed
```

**Expected Result:** Submitted task information is retained correctly.

---

### 3.3.3 US-THM-002 – View Tasks

**User Story:** As a registered user, I want to view my tasks so that I can review the activities I need to complete.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-004 – Successfully View Tasks

**Scenario:** User views existing tasks.

**Acceptance Criteria:**

```gherkin
Given the user has created tasks
When the user opens the task list
Then the system retrieves and displays the user's tasks
And displays the available task information
```

**Expected Result:** The user can review their saved tasks.

#### AC-THM-005 – Display an Empty State When No Tasks Exist

**Scenario:** User has not created any tasks.

**Acceptance Criteria:**

```gherkin
Given the user has no saved tasks
When the user opens the task list
Then the system displays an appropriate empty state
And does not display fabricated task information
```

**Expected Result:** An appropriate empty state is displayed.

#### AC-THM-006 – Display Updated Task Information

**Scenario:** User views tasks after modifying an existing task.

**Acceptance Criteria:**

```gherkin
Given the user has updated an existing task
When the user views the task list
Then the system displays the latest saved task information
```

**Expected Result:** The task list reflects saved changes.

---

### 3.3.4 US-THM-003 – Edit Task

**User Story:** As a registered user, I want to edit my tasks so that I can update or correct task information.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-007 – Successfully Update a Task

**Scenario:** User updates an existing task.

**Acceptance Criteria:**

```gherkin
Given the user has an existing task
When the user changes its editable information
And saves the changes using valid values
Then the system updates the existing task
And displays the updated information
```

**Expected Result:** The task is updated successfully.

#### AC-THM-008 – Reject Invalid Task Updates

**Scenario:** User submits invalid or incomplete task information.

**Acceptance Criteria:**

```gherkin
Given the user is editing an existing task
When the user submits invalid or incomplete information
Then the system rejects the invalid update
And identifies the applicable validation errors
And preserves the previously saved task information
```

**Expected Result:** Invalid updates do not overwrite valid task information.

#### AC-THM-009 – Handle Updates to Unavailable Tasks

**Scenario:** User attempts to update a task that does not exist or is unavailable.

**Acceptance Criteria:**

```gherkin
Given the requested task does not exist
Or is no longer available to the user
When the user attempts to update it
Then the system rejects the update
And provides appropriate feedback
```

**Expected Result:** An unavailable task cannot be updated.

---

### 3.3.5 US-THM-004 – Delete Task

**User Story:** As a registered user, I want to delete a task so that I can remove tasks that are no longer needed.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-010 – Successfully Delete a Task

**Scenario:** User deletes an existing task.

**Acceptance Criteria:**

```gherkin
Given the user has an existing task
When the user confirms the deletion
Then the system deletes the selected task
And removes it from the active task list
```

**Expected Result:** The selected task is deleted successfully.

#### AC-THM-011 – Cancel Task Deletion

**Scenario:** User cancels the deletion operation.

**Acceptance Criteria:**

```gherkin
Given the user has selected a task for deletion
When the user cancels the deletion operation
Then the system does not delete the task
And preserves its existing information
```

**Expected Result:** Cancelling deletion preserves the task.

#### AC-THM-012 – Handle Deletion of an Unavailable Task

**Scenario:** User attempts to delete a nonexistent or inaccessible task.

**Acceptance Criteria:**

```gherkin
Given the requested task is unavailable
When the user attempts to delete it
Then the system handles the request appropriately
And does not falsely report successful deletion
```

**Expected Result:** The unsuccessful deletion operation is communicated appropriately.

---

### 3.3.6 US-THM-005 – Assign Priority

**User Story:** As a registered user, I want to assign a priority to my tasks so that I can identify which tasks need more attention.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-013 – Assign an Available Task Priority

**Scenario:** User assigns a priority to a task.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a task
When the user selects an available priority
And saves the task
Then the system associates the selected priority with the task
And displays the assigned priority when the task is viewed
```

**Expected Result:** The selected task priority is saved and displayed correctly.

#### AC-THM-014 – Update an Existing Task Priority

**Scenario:** User changes a task's priority.

**Acceptance Criteria:**

```gherkin
Given the user has a task with an assigned priority
When the user selects another available priority
And saves the changes
Then the system updates the task priority
And displays the newly selected priority
```

**Expected Result:** The updated priority replaces the previous priority.

#### AC-THM-015 – Reject an Invalid Task Priority

**Scenario:** User submits an unsupported priority value.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a task
When an unsupported priority value is submitted
Then the system rejects the invalid value
And does not save an incorrectly assigned priority
```

**Expected Result:** Only supported task priority values can be assigned.

---

### 3.3.7 US-THM-006 – Set Due Date

**User Story:** As a registered user, I want to set a due date for my tasks so that I can identify when they need to be completed.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-016 – Successfully Assign a Task Due Date

**Scenario:** User assigns a due date to a task.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a task
When the user selects a valid due date
And saves the task
Then the system associates the selected due date with the task
And displays the due date when the task is viewed
```

**Expected Result:** The selected due date is saved correctly.

#### AC-THM-017 – Update an Existing Task Due Date

**Scenario:** User changes an existing task's due date.

**Acceptance Criteria:**

```gherkin
Given the user has a task with an assigned due date
When the user selects another valid due date
And saves the changes
Then the system updates the task due date
And displays the updated date
```

**Expected Result:** The updated due date replaces the previous date.

#### AC-THM-018 – Allow Tasks Without a Due Date

**Scenario:** User creates a task without assigning a due date.

**Acceptance Criteria:**

```gherkin
Given the user is creating a task
When the user does not assign a due date
And provides all other required information
Then the system allows the task to be saved
And does not assign an unintended due date
```

**Expected Result:** A task can exist without a due date.

---

### 3.3.8 US-THM-007 – Update Task Completion Status

**User Story:** As a registered user, I want to update the completion status of my tasks so that I can track which activities are completed and which remain pending.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-019 – Mark a Task as Completed

**Scenario:** User marks an incomplete task as completed.

**Acceptance Criteria:**

```gherkin
Given the user has an incomplete task
When the user marks the task as completed
Then the system updates the task completion status
And displays the task as completed
```

**Expected Result:** The task is marked as completed.

#### AC-THM-020 – Update a Completed Task to an Incomplete Status

**Scenario:** User changes a completed task back to an incomplete status.

**Acceptance Criteria:**

```gherkin
Given the user has a completed task
When the user changes its status to an incomplete status
Then the system updates the task status
And displays the task using the updated status
```

**Expected Result:** The task reflects the latest selected completion status.

#### AC-THM-021 – Preserve Task Information When Updating Status

**Scenario:** User changes only a task's completion status.

**Acceptance Criteria:**

```gherkin
Given the user has an existing task
When the user changes only its completion status
Then the system updates the completion status
And preserves the other saved task information
```

**Expected Result:** Changing task status does not unintentionally modify other task information.

---

### 3.3.9 US-THM-008 – Organize Tasks Using Categories

**User Story:** As a registered user, I want to organize my tasks using categories so that I can group and review related tasks.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-022 – Display Available Task Categories

**Scenario:** User accesses task category selection.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a task
When the user accesses category selection
Then the system displays the available predefined task categories
```

**Expected Result:** The user can select from the approved predefined task categories.

#### AC-THM-023 – Successfully Assign a Task Category

**Scenario:** User assigns an available category to a task.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a task
When the user selects an available category
And saves the task
Then the system associates the selected category with the task
And displays the category when the task is viewed
```

**Expected Result:** The selected category is associated with the task.

#### AC-THM-024 – Update a Task Category

**Scenario:** User changes the category assigned to a task.

**Acceptance Criteria:**

```gherkin
Given the user has an existing categorized task
When the user selects another available category
And saves the changes
Then the system updates the task category
And displays the task under the updated category
```

**Expected Result:** The task is associated with its latest saved category.

#### AC-THM-025 – Reject Invalid Task Category Assignment

**Scenario:** User submits an unsupported task category.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a task
When an unsupported category value is submitted
Then the system rejects the invalid category
And does not save an incorrectly categorized task
```

**Expected Result:** Only supported task categories can be assigned.

---

### 3.3.10 US-THM-009 – Create Habit

**User Story:** As a registered user, I want to create a habit so that I can establish and track activities that I want to perform regularly.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-026 – Successfully Create a Habit

**Scenario:** User creates a habit using valid information.

**Acceptance Criteria:**

```gherkin
Given the user is accessing Habit Management
When the user enters valid habit information
And saves the habit
Then the system validates the submitted information
And creates the habit successfully
And makes it available in the habit list
```

**Expected Result:** The habit is created successfully.

#### AC-THM-027 – Prevent Habit Creation with Missing Required Information

**Scenario:** User submits a habit without required information.

**Acceptance Criteria:**

```gherkin
Given the user is creating a habit
When the user leaves one or more required fields empty
And attempts to save the habit
Then the system prevents the habit from being saved
And identifies the missing required information
```

**Expected Result:** Incomplete habits cannot be saved.

#### AC-THM-028 – Preserve Habit Configuration

**Scenario:** User creates a habit with valid configuration information.

**Acceptance Criteria:**

```gherkin
Given the user is creating a habit
When the user provides valid habit information and configuration
And saves the habit
Then the system stores the submitted information
And makes the saved configuration available when the habit is viewed
```

**Expected Result:** The habit's information and configuration are retained correctly.

---

### 3.3.11 US-THM-010 – View Habits

**User Story:** As a registered user, I want to view my habits so that I can review the habits I am tracking.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-029 – Successfully View Habits

**Scenario:** User views existing habits.

**Acceptance Criteria:**

```gherkin
Given the user has created habits
When the user opens the habit list
Then the system retrieves and displays the user's habits
And displays their available information
```

**Expected Result:** The user can review saved habits.

#### AC-THM-030 – Display an Empty State When No Habits Exist

**Scenario:** User has not created any habits.

**Acceptance Criteria:**

```gherkin
Given the user has no saved habits
When the user opens the habit list
Then the system displays an appropriate empty state
And does not display fabricated habit information
```

**Expected Result:** An appropriate empty state is displayed.

#### AC-THM-031 – Display Updated Habit Information

**Scenario:** User views habits after updating a habit.

**Acceptance Criteria:**

```gherkin
Given the user has updated an existing habit
When the user views the habit list
Then the system displays the latest saved habit information
```

**Expected Result:** The habit list reflects saved changes.

---

### 3.3.12 US-THM-011 – Edit Habit

**User Story:** As a registered user, I want to edit my habits so that I can update their information and configuration when needed.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-032 – Successfully Update a Habit

**Scenario:** User updates an existing habit.

**Acceptance Criteria:**

```gherkin
Given the user has an existing habit
When the user changes its editable information
And saves the changes using valid values
Then the system updates the habit
And displays the updated information
```

**Expected Result:** The habit is updated successfully.

#### AC-THM-033 – Reject Invalid Habit Updates

**Scenario:** User submits invalid or incomplete habit information.

**Acceptance Criteria:**

```gherkin
Given the user is editing an existing habit
When the user submits invalid or incomplete information
Then the system rejects the update
And identifies the applicable validation errors
And preserves the previously saved habit information
```

**Expected Result:** Invalid updates do not overwrite valid saved information.

#### AC-THM-034 – Handle Updates to Unavailable Habits

**Scenario:** User attempts to update a nonexistent or unavailable habit.

**Acceptance Criteria:**

```gherkin
Given the requested habit is unavailable
When the user attempts to update it
Then the system rejects the update
And provides appropriate feedback
```

**Expected Result:** An unavailable habit cannot be updated.

#### AC-THM-035 – Preserve Existing Completion History When Editing Habit Configuration

**Scenario:** User changes an existing habit's configuration.

**Acceptance Criteria:**

```gherkin
Given the user has a habit with existing completion history
When the user updates the habit's configuration
Then the system saves the updated configuration
And preserves previously recorded completion history
And does not rewrite historical completion records
```

**Expected Result:** Editing a habit does not unintentionally alter its historical records.

---

### 3.3.13 US-THM-012 – Delete Habit

**User Story:** As a registered user, I want to delete a habit so that I can remove habits that I no longer want to track.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-036 – Successfully Delete a Habit

**Scenario:** User deletes an existing habit.

**Acceptance Criteria:**

```gherkin
Given the user has an existing habit
When the user confirms the deletion
Then the system deletes the selected habit
And removes it from the active habit list
```

**Expected Result:** The selected habit is deleted successfully.

#### AC-THM-037 – Cancel Habit Deletion

**Scenario:** User cancels the habit deletion operation.

**Acceptance Criteria:**

```gherkin
Given the user has selected a habit for deletion
When the user cancels the deletion operation
Then the system does not delete the habit
And preserves its existing information
```

**Expected Result:** Cancelling deletion preserves the habit.

#### AC-THM-038 – Handle Deletion of an Unavailable Habit

**Scenario:** User attempts to delete a nonexistent or inaccessible habit.

**Acceptance Criteria:**

```gherkin
Given the requested habit is unavailable
When the user attempts to delete it
Then the system handles the request appropriately
And does not falsely report successful deletion
```

**Expected Result:** The unsuccessful deletion operation is communicated appropriately.

---

### 3.3.14 US-THM-013 – Configure Habit Frequency

**User Story:** As a registered user, I want to configure the frequency of my habits so that I can define how often I intend to perform them.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-039 – Configure a Daily Habit

**Scenario:** User configures a habit to occur daily.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a habit
When the user selects the daily frequency
And saves the habit
Then the system stores the daily frequency
And schedules the habit for each applicable day
```

**Expected Result:** The habit follows a daily schedule within its configured date range.

#### AC-THM-040 – Configure a Selected-Weekday Habit

**Scenario:** User configures a habit for selected weekdays.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a habit
When the user selects specific weekdays
And saves the habit
Then the system stores the selected weekdays
And schedules the habit only for those weekdays
```

**Expected Result:** The habit follows the selected weekday schedule.

#### AC-THM-041 – Reject an Invalid Habit Frequency Configuration

**Scenario:** User submits an unsupported or incomplete frequency configuration.

**Acceptance Criteria:**

```gherkin
Given the user is configuring a habit frequency
When the submitted frequency configuration is invalid
Then the system rejects the invalid configuration
And identifies the applicable validation issue
And does not save an invalid schedule
```

**Expected Result:** Only valid supported frequency configurations can be saved.

#### AC-THM-042 – Update an Existing Habit Frequency

**Scenario:** User changes the frequency of an existing habit.

**Acceptance Criteria:**

```gherkin
Given the user has an existing habit
When the user changes its frequency
And saves the valid configuration
Then the system updates the future habit schedule
And preserves previously recorded completion history
```

**Expected Result:** Future scheduling follows the updated frequency without rewriting historical records.

---

### 3.3.15 US-THM-014 – Configure Habit Start and End Dates

**User Story:** As a registered user, I want to configure start and end dates for my habits so that I can define the period during which I want to track them.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-043 – Assign a Habit Start Date

**Scenario:** User assigns a start date to a habit.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a habit
When the user selects a valid start date
And saves the habit
Then the system stores the selected start date
And uses it when determining applicable habit occurrences
```

**Expected Result:** The habit uses the selected start date.

#### AC-THM-044 – Configure an Optional Habit End Date

**Scenario:** User assigns an end date to a habit.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a habit
When the user selects a valid end date
And saves the habit
Then the system stores the selected end date
And limits scheduled occurrences to the configured habit period
```

**Expected Result:** The habit is scheduled only within its configured date range.

#### AC-THM-045 – Allow a Habit Without an End Date

**Scenario:** User creates a habit without specifying an end date.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a habit
When the user provides a valid start date
And does not specify an end date
Then the system allows the habit to be saved
And treats the habit as having no configured end date
```

**Expected Result:** A habit can be configured without an end date.

#### AC-THM-046 – Reject an End Date Earlier Than the Start Date

**Scenario:** User configures an invalid habit date range.

**Acceptance Criteria:**

```gherkin
Given the user is configuring habit dates
When the selected end date is earlier than the start date
Then the system rejects the invalid date range
And identifies the applicable validation issue
And does not save the invalid configuration
```

**Expected Result:** The end date cannot be earlier than the start date.

#### AC-THM-047 – Update Habit Dates Without Rewriting History

**Scenario:** User changes the start or end date of an existing habit.

**Acceptance Criteria:**

```gherkin
Given the habit has previously recorded completion history
When the user updates its start date or end date
Then the system applies the updated dates to applicable scheduling
And preserves previously recorded completion history
And does not rewrite historical completion records
```

**Expected Result:** Date configuration changes affect applicable scheduling without altering recorded history.

---

### 3.3.16 US-THM-015 – Schedule Habit Occurrences

**User Story:** As a registered user, I want the system to schedule habit occurrences based on my configured frequency and dates so that I can track when each habit is expected to be performed.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-048 – Generate Daily Habit Occurrences

**Scenario:** System schedules a daily habit.

**Acceptance Criteria:**

```gherkin
Given the user has configured a daily habit
And the habit has an applicable start date
When the system generates its schedule
Then the system creates applicable occurrences for each scheduled day
And does not create occurrences outside the configured habit period
```

**Expected Result:** Daily occurrences follow the habit's configured dates.

#### AC-THM-049 – Generate Selected-Weekday Habit Occurrences

**Scenario:** System schedules a habit configured for selected weekdays.

**Acceptance Criteria:**

```gherkin
Given the user has configured a habit for selected weekdays
When the system generates its schedule
Then the system creates occurrences only on the selected weekdays
And respects the configured start date and optional end date
```

**Expected Result:** Occurrences follow the selected weekday configuration.

#### AC-THM-050 – Do Not Schedule Unselected Weekdays

**Scenario:** Habit is configured for specific weekdays.

**Acceptance Criteria:**

```gherkin
Given the habit is configured for selected weekdays
When the system evaluates a weekday that is not selected
Then the system does not create a scheduled occurrence for that day
```

**Expected Result:** Unselected weekdays are not treated as scheduled habit days.

#### AC-THM-051 – Do Not Schedule Occurrences Outside the Habit Date Range

**Scenario:** System evaluates dates outside the configured habit period.

**Acceptance Criteria:**

```gherkin
Given the habit has a configured start date and end date
When the system generates habit occurrences
Then the system does not schedule occurrences before the start date
Or after the end date
```

**Expected Result:** Habit occurrences remain within the configured date range.

#### AC-THM-052 – Apply Updated Habit Configuration to Future Scheduling

**Scenario:** User changes a habit's frequency or date configuration.

**Acceptance Criteria:**

```gherkin
Given the user has updated an existing habit configuration
When the system generates future habit occurrences
Then the system uses the latest saved configuration
And preserves historical scheduled and completion records
```

**Expected Result:** Future scheduling reflects the updated configuration while historical records remain unchanged.

---

### 3.3.17 US-THM-016 – Mark Habit Completed for Current Day

**User Story:** As a registered user, I want to mark a habit as completed for the current day so that I can record whether I performed the habit as scheduled.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-053 – Successfully Mark a Scheduled Habit as Completed

**Scenario:** User completes a scheduled habit.

**Acceptance Criteria:**

```gherkin
Given the user has a habit occurrence scheduled for the current day
When the user marks the occurrence as completed
Then the system records the completion
And displays the occurrence as completed
```

**Expected Result:** The scheduled habit occurrence is recorded as completed.

#### AC-THM-054 – Prevent Completion of an Unscheduled Occurrence

**Scenario:** User attempts to mark a habit completed on an unscheduled day.

**Acceptance Criteria:**

```gherkin
Given the habit has no scheduled occurrence for the current day
When the user attempts to mark it as completed for that day
Then the system does not create an invalid scheduled completion
```

**Expected Result:** Completion tracking respects the configured habit schedule.

#### AC-THM-055 – Prevent Duplicate Completion Records

**Scenario:** User attempts to complete the same scheduled occurrence more than once.

**Acceptance Criteria:**

```gherkin
Given the habit occurrence is already recorded as completed
When the user attempts to mark the same occurrence completed again
Then the system prevents duplicate completion records
And preserves the existing completion record
```

**Expected Result:** One scheduled occurrence does not produce duplicate completion records.

#### AC-THM-056 – Maintain Completion History After Recording

**Scenario:** User marks a scheduled occurrence completed.

**Acceptance Criteria:**

```gherkin
Given the user has a scheduled habit occurrence
When the user successfully marks it as completed
Then the system maintains the completion record in habit history
And makes the updated history available for review
```

**Expected Result:** Successful completion is retained in historical records.

---

### 3.3.18 US-THM-017 – Maintain Daily Habit Completion History

**User Story:** As a registered user, I want the system to maintain daily habit completion history so that I can track my past habit performance.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-057 – Maintain a Completion Record for Each Completed Occurrence

**Scenario:** User completes a scheduled habit occurrence.

**Acceptance Criteria:**

```gherkin
Given the user has a scheduled habit occurrence
When the occurrence is marked as completed
Then the system stores the completion against the correct habit and date
And maintains the record for historical review
```

**Expected Result:** Completion history is associated with the correct habit and scheduled date.

#### AC-THM-058 – Maintain Separate Records for Different Scheduled Dates

**Scenario:** User completes the same habit on different scheduled days.

**Acceptance Criteria:**

```gherkin
Given the user has the same habit scheduled on multiple days
When the user completes the habit on different scheduled days
Then the system maintains a separate completion record for each occurrence
And does not combine different dates into one occurrence
```

**Expected Result:** Completion history distinguishes individual scheduled occurrences.

#### AC-THM-059 – Preserve Historical Completion Records

**Scenario:** User reviews history after changing the habit configuration.

**Acceptance Criteria:**

```gherkin
Given the user has existing habit completion records
When the user changes the habit frequency or date configuration
Then the system preserves previously recorded completion history
And does not recalculate past completion records using the new configuration
```

**Expected Result:** Historical completion records remain intact.

---

### 3.3.19 US-THM-018 – View Habit Completion History

**User Story:** As a registered user, I want to view my habit completion history so that I can review my past consistency.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-060 – Successfully View Habit Completion History

**Scenario:** User views the history of a habit.

**Acceptance Criteria:**

```gherkin
Given the user has a habit with recorded completion history
When the user opens its completion history
Then the system displays the available historical occurrences
And identifies their completion information
```

**Expected Result:** The user can review recorded habit history.

#### AC-THM-061 – Display Completed and Missed Occurrences Correctly

**Scenario:** User reviews past scheduled occurrences.

**Acceptance Criteria:**

```gherkin
Given the habit has past scheduled occurrences
When the user views its completion history
Then the system identifies completed occurrences correctly
And identifies missed occurrences that were not completed
```

**Expected Result:** Completed and missed occurrences are distinguished correctly.

#### AC-THM-062 – Do Not Display Unscheduled Dates as Missed

**Scenario:** User reviews a habit configured for selected weekdays.

**Acceptance Criteria:**

```gherkin
Given the habit is scheduled only for selected weekdays
When the user reviews dates that were not scheduled
Then the system does not classify those dates as missed occurrences
```

**Expected Result:** Only scheduled occurrences can be classified as missed.

#### AC-THM-063 – Display an Empty State When No Completion History Exists

**Scenario:** User has not completed any habit occurrences.

**Acceptance Criteria:**

```gherkin
Given the user has no recorded habit completion history
When the user opens completion history
Then the system displays an appropriate empty state
And does not display fabricated completion records
```

**Expected Result:** An appropriate empty state is displayed.

---

### 3.3.20 US-THM-019 – View Basic Habit Progress

**User Story:** As a registered user, I want to view basic habit progress so that I can understand how consistently I am performing my habits.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-064 – Display Basic Habit Progress

**Scenario:** User views habit progress.

**Acceptance Criteria:**

```gherkin
Given the user has a habit with scheduled occurrences
When the user opens its progress overview
Then the system displays the available progress information
And reflects the habit's recorded completion information
```

**Expected Result:** Habit progress reflects saved completion information.

#### AC-THM-065 – Update Progress After Habit Completion

**Scenario:** User completes another scheduled occurrence.

**Acceptance Criteria:**

```gherkin
Given the user is viewing habit progress
When the user successfully completes another scheduled occurrence
Then the system updates the relevant progress information
And reflects the newly recorded completion
```

**Expected Result:** Habit progress reflects newly recorded completions.

#### AC-THM-066 – Avoid Invalid Progress Calculation Without Scheduled Occurrences

**Scenario:** A habit has no applicable scheduled occurrences for the evaluated period.

**Acceptance Criteria:**

```gherkin
Given the habit has no scheduled occurrences in the evaluated period
When the system calculates habit progress
Then the system does not perform an invalid division
And identifies the progress rate as not applicable
```

**Expected Result:** The system handles the absence of scheduled occurrences without a divide-by-zero error.

---

### 3.3.21 US-THM-020 – View Task Completion Status and Progress

**User Story:** As a registered user, I want to view task completion status and progress so that I can understand how much of my task workload has been completed.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-067 – Display Task Completion Status

**Scenario:** User reviews task completion information.

**Acceptance Criteria:**

```gherkin
Given the user has tasks with different completion statuses
When the user views task information or its progress overview
Then the system displays each task's current completion status correctly
```

**Expected Result:** Task completion status is displayed accurately.

#### AC-THM-068 – Display Task Completion Progress

**Scenario:** User reviews overall task completion progress.

**Acceptance Criteria:**

```gherkin
Given the user has multiple tasks
When the user opens the task progress overview
Then the system displays task completion information
And reflects the number or proportion of completed tasks
relative to the tasks included in the overview
```

**Expected Result:** Task progress is based on actual saved task statuses.

#### AC-THM-069 – Update Task Progress After Status Changes

**Scenario:** User changes the completion status of a task.

**Acceptance Criteria:**

```gherkin
Given the user has an existing task progress overview
When the user changes a task's completion status
Then the system updates the relevant task progress information
And reflects the latest saved status
```

**Expected Result:** Task progress remains consistent with task completion statuses.

#### AC-THM-070 – Handle an Empty Task Collection

**Scenario:** User has no tasks available for progress calculation.

**Acceptance Criteria:**

```gherkin
Given the user has no tasks
When the user opens the task progress overview
Then the system displays an appropriate empty or not-applicable state
And does not produce an invalid progress calculation
```

**Expected Result:** No invalid task progress percentage is calculated.

---

### 3.3.22 US-THM-021 – View Habit Completion Rates for Selected Period

**User Story:** As a registered user, I want to view habit completion rates for a selected period so that I can measure my consistency over time.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-071 – Calculate Habit Completion Rate

**Scenario:** User views a habit completion rate for a period containing scheduled occurrences.

**Acceptance Criteria:**

```gherkin
Given the habit has scheduled occurrences within the selected period
When the user requests its completion rate
Then the system calculates the rate using completed scheduled occurrences
and total scheduled occurrences within that period
```

**Expected Result:** The completion rate is calculated as:

`Completion Rate = (Completed Scheduled Occurrences / Total Scheduled Occurrences) × 100`

#### AC-THM-072 – Include Only Scheduled Occurrences in the Calculation

**Scenario:** User reviews a period containing both scheduled and unscheduled dates.

**Acceptance Criteria:**

```gherkin
Given the habit has scheduled and unscheduled dates within the selected period
When the system calculates the completion rate
Then the system includes only scheduled occurrences
And excludes unscheduled dates from the calculation
```

**Expected Result:** Unscheduled dates do not reduce the habit completion rate.

#### AC-THM-073 – Exclude Future Occurrences from Missed Occurrences

**Scenario:** User views a completion rate while future scheduled occurrences remain.

**Acceptance Criteria:**

```gherkin
Given the selected period includes future scheduled occurrences
When the system calculates habit completion performance
Then future occurrences are not classified as missed
And the system does not treat an unelapsed scheduled day as a missed occurrence
```

**Expected Result:** Only scheduled occurrences whose days have passed without completion can be classified as missed.

#### AC-THM-074 – Handle a Period with No Scheduled Occurrences

**Scenario:** Selected period contains no scheduled occurrences.

**Acceptance Criteria:**

```gherkin
Given the selected period contains no scheduled occurrences
When the user requests the habit completion rate
Then the system identifies the rate as not applicable
And does not divide by zero
```

**Expected Result:** The completion rate is not applicable.

#### AC-THM-075 – Recalculate Completion Rate After a Completion Update

**Scenario:** User records a new completion or updates an eligible occurrence.

**Acceptance Criteria:**

```gherkin
Given the user has a calculated habit completion rate
When an eligible scheduled occurrence's completion information changes
Then the system recalculates the completion rate
And displays the updated result
```

**Expected Result:** The completion rate reflects the latest valid completion records.

---

### 3.3.23 US-THM-022 – Review Habit Completion History Over Selected Period

**User Story:** As a registered user, I want to review habit completion history over a selected period so that I can understand my performance during a specific time range.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-076 – Select a Period for Habit History Review

**Scenario:** User selects a period for reviewing habit history.

**Acceptance Criteria:**

```gherkin
Given the user is viewing habit completion history
When the user selects a valid period
Then the system retrieves habit occurrences within the selected period
And displays the relevant historical information
```

**Expected Result:** Habit history reflects the selected period.

#### AC-THM-077 – Display Only Occurrences Within the Selected Period

**Scenario:** User selects a period that excludes some habit occurrences.

**Acceptance Criteria:**

```gherkin
Given the habit has scheduled occurrences inside and outside the selected period
When the user reviews habit history
Then the system displays only occurrences within the selected period
And excludes occurrences outside that period
```

**Expected Result:** Historical results respect the selected date range.

#### AC-THM-078 – Reject an Invalid Habit History Date Range

**Scenario:** User selects an invalid date range.

**Acceptance Criteria:**

```gherkin
Given the user is selecting a date range for habit history
When the selected start date is later than the end date
Then the system rejects the invalid range
And provides appropriate validation feedback
```

**Expected Result:** Invalid date ranges are not accepted.

#### AC-THM-079 – Display an Empty State for a Period Without Occurrences

**Scenario:** User selects a period without applicable scheduled occurrences.

**Acceptance Criteria:**

```gherkin
Given the selected period contains no applicable habit occurrences
When the user reviews habit history
Then the system displays an appropriate empty state
And does not display unrelated historical occurrences
```

**Expected Result:** The selected period is displayed without unrelated records.

---

### 3.3.24 US-THM-023 – Distinguish Completed, Missed, and Upcoming Habit Occurrences

**User Story:** As a registered user, I want to distinguish completed, missed, and upcoming habit occurrences so that I can understand the current state of each scheduled habit.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-THM-080 – Identify Completed Habit Occurrences

**Scenario:** User reviews a scheduled occurrence that has been completed.

**Acceptance Criteria:**

```gherkin
Given a scheduled habit occurrence has been marked completed
When the user views the habit schedule or history
Then the system identifies that occurrence as completed
```

**Expected Result:** Completed occurrences are displayed with the correct status.

#### AC-THM-081 – Identify Missed Habit Occurrences

**Scenario:** User reviews a past scheduled occurrence that was not completed.

**Acceptance Criteria:**

```gherkin
Given a scheduled habit occurrence belongs to a day that has passed
And the occurrence has not been marked completed
When the user views the habit schedule or history
Then the system identifies that occurrence as missed
```

**Expected Result:** Past uncompleted scheduled occurrences are identified as missed.

#### AC-THM-082 – Identify Upcoming Habit Occurrences

**Scenario:** User reviews future scheduled occurrences.

**Acceptance Criteria:**

```gherkin
Given a habit occurrence is scheduled for a future day
When the user views the habit schedule
Then the system identifies that occurrence as upcoming
And does not classify it as missed
```

**Expected Result:** Future scheduled occurrences are identified as upcoming.

#### AC-THM-083 – Do Not Classify Unscheduled Dates as Missed

**Scenario:** User reviews a date that is not part of the habit schedule.

**Acceptance Criteria:**

```gherkin
Given a date is not included in the habit's configured schedule
When the user views habit occurrences
Then the system does not create or display a missed occurrence for that date
```

**Expected Result:** Missed status applies only to scheduled occurrences.

#### AC-THM-084 – Update Occurrence Status After Completion

**Scenario:** User completes an occurrence that was previously shown as upcoming.

**Acceptance Criteria:**

```gherkin
Given the user has a scheduled habit occurrence
When the user marks the occurrence as completed
Then the system updates its status to completed
And displays the updated status in the relevant habit views
```

**Expected Result:** Occurrence status remains consistent across habit views.

---

### 3.3.25 Module-Level Business and Validation Rules

The following rules apply to the Task & Habit Management module.

#### Task Management Rules

1. Required task information must be provided before saving.
2. Tasks can be created, viewed, edited, and deleted.
3. Task priority must use an available supported priority value.
4. A task can exist without a due date.
5. Task completion status must reflect the latest saved user action.
6. Tasks must support the approved predefined categories.
7. Updating a task must not unintentionally modify unrelated information.
8. Invalid updates must not overwrite previously saved valid information.
9. Deleting a task must not falsely report success when deletion fails.

#### Habit Management Rules

10. A habit must have valid required information before it can be saved.
11. Supported habit frequencies are:
    - Daily.
    - Selected weekdays.
12. A habit must have a start date.
13. An end date is optional.
14. When an end date is provided, it must not be earlier than the start date.
15. Habit occurrences must follow the configured frequency and date range.
16. Unselected weekdays must not generate scheduled occurrences.
17. Only scheduled occurrences can be marked completed.
18. Duplicate completion records for the same occurrence must not be created.
19. Previously recorded completion history must be preserved when the habit configuration changes.
20. A missed occurrence can only be identified after its scheduled day has passed without completion.
21. Future scheduled occurrences must be identified as upcoming, not missed.
22. Unscheduled dates must not be identified as missed.
23. Completion rate must be calculated using:

    `Completion Rate = (Completed Scheduled Occurrences / Total Scheduled Occurrences) × 100`

24. When there are no scheduled occurrences in the evaluated period, completion rate must be identified as not applicable.
25. Habit history and progress must reflect valid saved completion records.

#### Progress and Data Consistency Rules

26. Task progress must be based on the saved completion statuses of applicable tasks.
27. Habit progress must be based on scheduled occurrences and their completion information.
28. Task status changes must update relevant task progress.
29. Habit completion updates must update relevant habit progress.
30. Historical habit records must not be rewritten using new frequency or date configurations.
31. Unavailable or inaccessible records must not be modified or deleted through invalid requests.

### 3.3.26 Error and Feedback Requirements

| Scenario | Expected Feedback |
|---|---|
| Successful task creation | Confirmation that the task was created. |
| Missing task information | Identification of missing required information. |
| Invalid task update | Identification of applicable validation errors. |
| Successful task update | Confirmation that task information was updated. |
| Successful task deletion | Confirmation that the task was deleted. |
| Cancelled task deletion | Indication that the task was not deleted. |
| Invalid priority | Notification that the selected priority is unsupported. |
| Invalid category | Notification that the selected category is unsupported. |
| Successful habit creation | Confirmation that the habit was created. |
| Missing habit information | Identification of missing required information. |
| Invalid habit frequency | Notification that the frequency configuration is invalid. |
| Invalid habit date range | Notification that the selected date range is invalid. |
| Successful habit update | Confirmation that habit information was updated. |
| Successful habit deletion | Confirmation that the habit was deleted. |
| Cancelled habit deletion | Indication that the habit was not deleted. |
| Successful habit completion | Confirmation that the occurrence was marked completed. |
| Duplicate completion attempt | Indication that the occurrence is already completed. |
| Unscheduled completion attempt | Appropriate feedback that no scheduled occurrence exists for the selected day. |
| No task records | Appropriate task empty state. |
| No habit records | Appropriate habit empty state. |
| No completion history | Appropriate completion-history empty state. |
| No scheduled occurrences | Progress rate identified as not applicable. |
| Unavailable task or habit | Notification that the requested record cannot be found or accessed. |
| Failed operation | Appropriate feedback without falsely reporting success. |

Exact user-facing message wording must be finalized during UI and detailed feature design.

### 3.3.27 Section Summary

This section defines detailed acceptance criteria for all 23 Task & Habit Management user stories.

The criteria cover task creation and management, task priority and due dates, completion status, task categories, habit creation and configuration, scheduling, daily completion, history, progress calculation, and occurrence classification.

**Acceptance Criteria Count:** 84

**User Stories Covered:** 23

**Priority Distribution:**
- Must Have: 23 user stories.
- Should Have: 0 user stories.
- Could Have: 0 user stories.

**Release Scope:**
- MVP: 23 user stories.
- Future: 0 user stories.

All acceptance criteria are identified using the `AC-THM` prefix and reference their corresponding User Story IDs.
