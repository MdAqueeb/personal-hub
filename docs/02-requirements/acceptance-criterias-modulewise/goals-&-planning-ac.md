## 3.6 Goals & Planning

### 3.6.1 Module Overview

The Goals & Planning module allows registered users to define personal goals, organize them, break them into milestones, track progress, and review their achievements over time.

The module supports:

- Creating, viewing, editing, and deleting goals.
- Assigning goal start dates and target dates.
- Organizing goals using categories.
- Managing goal statuses.
- Creating and managing milestones.
- Tracking milestone completion.
- Recording progress manually.
- Calculating progress using milestones or manual updates.
- Maintaining and reviewing progress history.
- Viewing goals according to their statuses.
- Identifying goals whose target dates have passed.
- Linking existing tasks to goals and milestones.

The acceptance criteria also ensure that goal records, milestones, tasks, and progress information remain consistent without unintentionally duplicating or deleting related records.

### 3.6.2 US-GOL-001 – Create Goal

**User Story:** As a registered user, I want to create a personal goal so that I can define something I want to achieve.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-001 – Successfully Create a Goal

**Scenario:** User creates a goal using valid information.

**Preconditions:**
- User is authenticated.
- Goals functionality is available.

**Acceptance Criteria:**

```gherkin
Given the user is accessing the Goals section
When the user enters valid goal information
And submits the goal
Then the system validates the submitted information
And saves the goal successfully
And makes the goal available in the goals list
```

**Expected Result:** The goal is created successfully.

#### AC-GOL-002 – Prevent Goal Creation Without Required Information

**Scenario:** User attempts to create a goal without its required information.

**Acceptance Criteria:**

```gherkin
Given the user is creating a goal
When the user leaves a required field empty
And attempts to save the goal
Then the system prevents the goal from being saved
And identifies the missing required information
```

**Expected Result:** A goal cannot be created without its required information.

#### AC-GOL-003 – Preserve Entered Goal Information

**Scenario:** User submits a valid goal.

**Acceptance Criteria:**

```gherkin
Given the user has entered valid goal information
When the user successfully saves the goal
Then the system stores the submitted information correctly
And displays the saved information when the goal is viewed
```

**Expected Result:** All submitted goal information is retained correctly.

#### AC-GOL-004 – Prevent Duplicate Submission During Goal Creation

**Scenario:** User submits the same goal creation request more than once due to repeated interaction.

**Acceptance Criteria:**

```gherkin
Given the user has submitted a goal creation request
When the same submission is repeated unintentionally
Then the system handles the repeated request safely
And does not create unintended duplicate goal records
```

**Expected Result:** Repeated submission does not unintentionally create duplicate goals.

---

### 3.6.3 US-GOL-002 – View Goals

**User Story:** As a registered user, I want to view my personal goals so that I can review what I am working toward.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-005 – Successfully View Existing Goals

**Scenario:** User views previously created goals.

**Acceptance Criteria:**

```gherkin
Given the user has previously created goals
When the user opens the Goals section
Then the system retrieves the user's saved goals
And displays the available goal information
```

**Expected Result:** The user can view previously created goals.

#### AC-GOL-006 – View Individual Goal Details

**Scenario:** User opens a particular goal.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal
When the user selects that goal
Then the system displays its saved information
Including its available dates, status, category, and progress information
```

**Expected Result:** The selected goal's information is displayed correctly.

#### AC-GOL-007 – Display an Empty State When No Goals Exist

**Scenario:** User has not created any goals.

**Acceptance Criteria:**

```gherkin
Given the user has no saved goals
When the user opens the Goals section
Then the system displays an appropriate empty state
And does not display fabricated goal information
```

**Expected Result:** An appropriate empty state is displayed.

#### AC-GOL-008 – Display Updated Goal Information

**Scenario:** User views goals after updating a goal.

**Acceptance Criteria:**

```gherkin
Given the user has updated an existing goal
When the user views the Goals section
Then the system displays the latest saved goal information
```

**Expected Result:** The goals list reflects the latest saved information.

---

### 3.6.4 US-GOL-003 – Edit Goal

**User Story:** As a registered user, I want to edit my goals so that I can update their information when my plans change.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-009 – Successfully Update a Goal

**Scenario:** User edits an existing goal.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal
When the user changes its editable information
And saves the changes using valid information
Then the system updates the existing goal
And displays the updated information
```

**Expected Result:** The goal is updated successfully.

#### AC-GOL-010 – Reject Invalid Goal Updates

**Scenario:** User submits an invalid goal update.

**Acceptance Criteria:**

```gherkin
Given the user is editing an existing goal
When the user submits information that fails applicable validation
Then the system rejects the update
And identifies the applicable validation issue
And preserves the previously saved goal information
```

**Expected Result:** Invalid updates do not overwrite valid saved information.

#### AC-GOL-011 – Preserve Unchanged Goal Information

**Scenario:** User updates only selected goal details.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal
When the user changes only selected goal information
And saves the valid changes
Then the system updates the changed information
And preserves the unchanged information
```

**Expected Result:** Updating one part of a goal does not unintentionally remove other saved information.

#### AC-GOL-012 – Handle Updates to Unavailable Goals

**Scenario:** User attempts to update a goal that is unavailable.

**Acceptance Criteria:**

```gherkin
Given the requested goal is unavailable
When the user attempts to update it
Then the system rejects the update
And provides appropriate feedback
```

**Expected Result:** An unavailable goal cannot be updated.

---

### 3.6.5 US-GOL-004 – Delete Goal

**User Story:** As a registered user, I want to delete goals so that I can remove goals that I no longer want to maintain.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-013 – Successfully Delete a Goal

**Scenario:** User deletes an existing goal.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal
When the user confirms the deletion
Then the system deletes the selected goal
And removes it from the active goals list
```

**Expected Result:** The selected goal is deleted successfully.

#### AC-GOL-014 – Cancel Goal Deletion

**Scenario:** User cancels the deletion operation.

**Acceptance Criteria:**

```gherkin
Given the user has selected a goal for deletion
When the user cancels the deletion operation
Then the system does not delete the goal
And preserves its existing information
```

**Expected Result:** Cancelling deletion preserves the goal.

#### AC-GOL-015 – Handle Deletion of an Unavailable Goal

**Scenario:** User attempts to delete an unavailable goal.

**Acceptance Criteria:**

```gherkin
Given the requested goal is unavailable
When the user attempts to delete it
Then the system handles the request appropriately
And does not falsely report successful deletion
```

**Expected Result:** An unsuccessful deletion operation is communicated appropriately.

#### AC-GOL-016 – Maintain Related Record Integrity When Deleting a Goal

**Scenario:** User deletes a goal that has associated milestones or linked tasks.

**Acceptance Criteria:**

```gherkin
Given the user has a goal associated with milestones or linked tasks
When the user deletes the goal
Then the system removes the applicable goal relationships
And does not unintentionally delete independently maintained tasks
And does not leave invalid active relationships
```

**Expected Result:** Deleting a goal does not unintentionally delete independently maintained task records.

---

### 3.6.6 US-GOL-005 – Set Start and Target Dates

**User Story:** As a registered user, I want to assign start and target dates to my goals so that I can plan when to begin and when I intend to achieve them.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-017 – Assign a Start Date

**Scenario:** User assigns a start date to a goal.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a goal
When the user selects a valid start date
And saves the goal
Then the system stores the selected start date
And displays it with the goal information
```

**Expected Result:** The selected start date is saved correctly.

#### AC-GOL-018 – Assign a Target Date

**Scenario:** User assigns a target date to a goal.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a goal
When the user selects a valid target date
And saves the goal
Then the system stores the selected target date
And displays it with the goal information
```

**Expected Result:** The selected target date is saved correctly.

#### AC-GOL-019 – Support Goals Without an Optional Date

**Scenario:** User creates or updates a goal without providing an optional date.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a goal
When the user leaves an optional date unassigned
And the remaining required information is valid
Then the system allows the goal to be saved
And represents the unassigned date appropriately
```

**Expected Result:** Optional dates do not prevent a valid goal from being saved.

#### AC-GOL-020 – Validate Goal Date Information

**Scenario:** User submits invalid date information.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a goal
When the user submits date information that violates applicable date validation rules
Then the system rejects the invalid date information
And identifies the applicable validation issue
```

**Expected Result:** Invalid goal date information is not saved.

#### AC-GOL-021 – Update Goal Dates

**Scenario:** User changes a goal's start or target date.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal with assigned dates
When the user changes its start date or target date
And saves the valid changes
Then the system updates the selected date information
And displays the latest saved dates
```

**Expected Result:** Goal dates can be updated successfully.

---

### 3.6.7 US-GOL-006 – Assign Goal Category

**User Story:** As a registered user, I want to assign categories to my goals so that I can organize goals by their purpose or area.

**Priority:** Should Have

**Release Scope:** MVP

#### AC-GOL-022 – Display Available Goal Categories

**Scenario:** User accesses goal category options.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a goal
When the user accesses category options
Then the system displays the available goal categories
```

**Expected Result:** Available goal categories are displayed.

#### AC-GOL-023 – Assign a Category to a Goal

**Scenario:** User assigns an available category to a goal.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a goal
When the user selects an available category
And saves the goal
Then the system associates the selected category with the goal
And displays the category when the goal is viewed
```

**Expected Result:** The selected category is saved correctly.

#### AC-GOL-024 – Update a Goal Category

**Scenario:** User changes the category of an existing goal.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal with an assigned category
When the user selects another available category
And saves the changes
Then the system updates the category association
And displays the latest selected category
```

**Expected Result:** The goal is associated with the newly selected category.

#### AC-GOL-025 – Handle Goals Without a Category

**Scenario:** User maintains a goal without assigning a category.

**Acceptance Criteria:**

```gherkin
Given the user has a goal without an assigned category
When the user views the goal
Then the system displays the goal correctly
And does not prevent access to the goal because its category is unassigned
```

**Expected Result:** A category is not required for general goal access.

---

### 3.6.8 US-GOL-007 – Update Goal Status

**User Story:** As a registered user, I want to update the status of my goals so that I can reflect their current state.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-026 – Display Available Goal Statuses

**Scenario:** User accesses goal status options.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a goal
When the user accesses goal status options
Then the system displays the supported statuses
Including Not Started, In Progress, Paused, Completed, and Cancelled
```

**Expected Result:** All approved goal statuses are available.

#### AC-GOL-027 – Successfully Update Goal Status

**Scenario:** User changes a goal's status.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal
When the user selects another supported status
And saves the change
Then the system updates the goal status
And displays the latest status
```

**Expected Result:** The goal status is updated successfully.

#### AC-GOL-028 – Preserve Goal Information During Status Changes

**Scenario:** User changes only the status of a goal.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal
When the user changes its status
Then the system updates the status
And preserves the goal's unrelated information
Including its dates, milestones, and linked task relationships
```

**Expected Result:** A status change does not unintentionally modify unrelated goal information.

#### AC-GOL-029 – Handle Invalid Goal Status Values

**Scenario:** User submits an unsupported goal status.

**Acceptance Criteria:**

```gherkin
Given the user is updating a goal status
When an unsupported status value is submitted
Then the system rejects the invalid status
And preserves the previously saved status
```

**Expected Result:** Only supported goal statuses can be saved.

#### AC-GOL-030 – Reflect Updated Status in Goal Views

**Scenario:** User reviews goals after changing a status.

**Acceptance Criteria:**

```gherkin
Given the user has successfully updated a goal status
When the user views the goal or reviews goals by status
Then the system displays the latest saved status
And reflects the goal in the appropriate status grouping
```

**Expected Result:** Goal status information remains consistent across relevant views.

---

### 3.6.9 US-GOL-008 – Create Milestones

**User Story:** As a registered user, I want to create milestones within my goals so that I can divide larger goals into smaller achievements.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-031 – Successfully Create a Milestone

**Scenario:** User creates a milestone under an existing goal.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal
When the user enters valid milestone information
And submits the milestone
Then the system saves the milestone
And associates it with the selected goal
```

**Expected Result:** The milestone is created and linked to the intended goal.

#### AC-GOL-032 – Prevent Milestone Creation Without Required Information

**Scenario:** User submits a milestone without required information.

**Acceptance Criteria:**

```gherkin
Given the user is creating a milestone
When the user leaves a required field empty
And attempts to save the milestone
Then the system prevents the milestone from being saved
And identifies the missing required information
```

**Expected Result:** A milestone cannot be created without its required information.

#### AC-GOL-033 – Maintain the Correct Goal Association

**Scenario:** User creates milestones under different goals.

**Acceptance Criteria:**

```gherkin
Given the user has multiple existing goals
When the user creates a milestone under a selected goal
Then the system associates the milestone only with the intended goal
And displays it under that goal
```

**Expected Result:** Milestones are associated with the correct goals.

#### AC-GOL-034 – Prevent Milestone Creation Under an Unavailable Goal

**Scenario:** User attempts to create a milestone under a goal that is unavailable.

**Acceptance Criteria:**

```gherkin
Given the selected goal is unavailable
When the user attempts to create a milestone under that goal
Then the system rejects the operation
And does not create an orphaned milestone
```

**Expected Result:** A milestone cannot be created without a valid parent goal.

---

### 3.6.10 US-GOL-009 – View Milestones

**User Story:** As a registered user, I want to view milestones associated with my goals so that I can review the smaller achievements required to complete them.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-035 – Successfully View Goal Milestones

**Scenario:** User views milestones belonging to a goal.

**Acceptance Criteria:**

```gherkin
Given the user has a goal containing milestones
When the user opens that goal
Then the system displays its associated milestones
And provides their available information
```

**Expected Result:** The user can view the milestones associated with the selected goal.

#### AC-GOL-036 – View Individual Milestone Details

**Scenario:** User selects an individual milestone.

**Acceptance Criteria:**

```gherkin
Given the user has an existing milestone
When the user selects that milestone
Then the system displays its saved information
And its associated goal
And its current completion status
```

**Expected Result:** The selected milestone's details are displayed correctly.

#### AC-GOL-037 – Display an Empty State When No Milestones Exist

**Scenario:** User opens a goal without milestones.

**Acceptance Criteria:**

```gherkin
Given the user has a goal without any milestones
When the user views that goal's milestones section
Then the system displays an appropriate empty state
And does not display fabricated milestone information
```

**Expected Result:** An appropriate empty state is displayed.

#### AC-GOL-038 – Display Updated Milestone Information

**Scenario:** User views milestones after updating one.

**Acceptance Criteria:**

```gherkin
Given the user has updated a milestone
When the user views the associated goal
Then the system displays the latest saved milestone information
```

**Expected Result:** Milestone information reflects the latest successful changes.

---

### 3.6.11 US-GOL-010 – Edit Milestones

**User Story:** As a registered user, I want to edit my milestones so that I can update their information when my goal plan changes.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-039 – Successfully Update a Milestone

**Scenario:** User edits an existing milestone.

**Acceptance Criteria:**

```gherkin
Given the user has an existing milestone
When the user changes its editable information
And saves the valid changes
Then the system updates the existing milestone
And displays the updated information
```

**Expected Result:** The milestone is updated successfully.

#### AC-GOL-040 – Reject Invalid Milestone Updates

**Scenario:** User submits invalid milestone information.

**Acceptance Criteria:**

```gherkin
Given the user is editing a milestone
When the user submits information that fails applicable validation
Then the system rejects the update
And identifies the applicable validation issue
And preserves the previously saved milestone information
```

**Expected Result:** Invalid updates do not overwrite valid milestone information.

#### AC-GOL-041 – Preserve Unchanged Milestone Information

**Scenario:** User changes only selected milestone information.

**Acceptance Criteria:**

```gherkin
Given the user has an existing milestone
When the user changes only selected milestone information
And saves the valid changes
Then the system updates the changed information
And preserves the unchanged information
```

**Expected Result:** Unchanged milestone information is retained.

#### AC-GOL-042 – Handle Updates to Unavailable Milestones

**Scenario:** User attempts to update an unavailable milestone.

**Acceptance Criteria:**

```gherkin
Given the requested milestone is unavailable
When the user attempts to update it
Then the system rejects the update
And provides appropriate feedback
```

**Expected Result:** An unavailable milestone cannot be updated.

---

### 3.6.12 US-GOL-011 – Delete Milestones

**User Story:** As a registered user, I want to delete milestones so that I can remove milestones that are no longer relevant to my goals.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-043 – Successfully Delete a Milestone

**Scenario:** User deletes an existing milestone.

**Acceptance Criteria:**

```gherkin
Given the user has an existing milestone
When the user confirms the deletion
Then the system deletes the selected milestone
And removes it from the associated goal's active milestone list
```

**Expected Result:** The selected milestone is deleted successfully.

#### AC-GOL-044 – Cancel Milestone Deletion

**Scenario:** User cancels milestone deletion.

**Acceptance Criteria:**

```gherkin
Given the user has selected a milestone for deletion
When the user cancels the deletion operation
Then the system does not delete the milestone
And preserves its existing information
```

**Expected Result:** Cancelling deletion preserves the milestone.

#### AC-GOL-045 – Handle Deletion of an Unavailable Milestone

**Scenario:** User attempts to delete an unavailable milestone.

**Acceptance Criteria:**

```gherkin
Given the requested milestone is unavailable
When the user attempts to delete it
Then the system handles the request appropriately
And does not falsely report successful deletion
```

**Expected Result:** An unsuccessful deletion operation is communicated appropriately.

#### AC-GOL-046 – Update Goal Progress After Milestone Deletion

**Scenario:** User deletes a milestone that contributes to milestone-based goal progress.

**Acceptance Criteria:**

```gherkin
Given the goal uses milestone-based progress calculation
And the goal contains multiple milestones
When the user successfully deletes one milestone
Then the system recalculates the goal's milestone-based progress
And uses the remaining milestones in the calculation
```

**Expected Result:** Milestone-based progress reflects the current set of milestones.

---

### 3.6.13 US-GOL-012 – Update Milestone Completion

**User Story:** As a registered user, I want to update milestone completion so that I can track which parts of my goals I have achieved.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-047 – Mark a Milestone as Completed

**Scenario:** User marks a milestone as completed.

**Acceptance Criteria:**

```gherkin
Given the user has an existing incomplete milestone
When the user marks the milestone as completed
Then the system updates its completion status
And displays the milestone as completed
```

**Expected Result:** The milestone is marked as completed successfully.

#### AC-GOL-048 – Update a Completed Milestone to Incomplete

**Scenario:** User reverses a milestone completion update.

**Acceptance Criteria:**

```gherkin
Given the user has a completed milestone
When the user changes its completion status to incomplete
Then the system updates the milestone's current status
And reflects the change in the goal's milestone-based progress
```

**Expected Result:** The milestone's completion status and related progress are updated correctly.

#### AC-GOL-049 – Update Goal Progress After Milestone Completion

**Scenario:** User completes a milestone under a goal using milestone-based progress.

**Acceptance Criteria:**

```gherkin
Given the goal uses milestone-based progress calculation
When the user marks a milestone as completed
Then the system updates the completed milestone count
And recalculates the goal's progress
And displays the updated progress
```

**Expected Result:** Goal progress reflects the latest milestone completion state.

#### AC-GOL-050 – Prevent Invalid Milestone Completion Updates

**Scenario:** User submits an unsupported completion status.

**Acceptance Criteria:**

```gherkin
Given the user is updating a milestone's completion status
When an unsupported status value is submitted
Then the system rejects the invalid update
And preserves the previously saved completion status
```

**Expected Result:** Only supported milestone completion states can be saved.

#### AC-GOL-051 – Maintain Milestone Completion Independently

**Scenario:** User updates the completion of one milestone.

**Acceptance Criteria:**

```gherkin
Given the user has multiple milestones under a goal
When the user updates one milestone's completion status
Then the system updates only the selected milestone
And preserves the completion status of other milestones
```

**Expected Result:** Updating one milestone does not unintentionally change other milestones.

---

### 3.6.14 US-GOL-013 – Manually Record or Update Goal Progress

**User Story:** As a registered user, I want to manually record or update goal progress so that I can track achievements even when I am not using milestones.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-052 – Successfully Record Manual Goal Progress

**Scenario:** User records progress manually.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal
And manual progress tracking is selected
When the user enters a valid progress value
And saves the update
Then the system stores the manual progress value
And displays the updated progress
```

**Expected Result:** Manual goal progress is recorded successfully.

#### AC-GOL-053 – Update Previously Recorded Manual Progress

**Scenario:** User changes previously recorded progress.

**Acceptance Criteria:**

```gherkin
Given the user has previously recorded manual progress
When the user enters another valid progress value
And saves the update
Then the system updates the current manual progress
And displays the latest saved value
```

**Expected Result:** Manual progress can be updated successfully.

#### AC-GOL-054 – Reject Invalid Manual Progress Values

**Scenario:** User submits an invalid progress value.

**Acceptance Criteria:**

```gherkin
Given the user is recording manual goal progress
When the user submits a value outside the supported progress range
Then the system rejects the value
And identifies the applicable validation issue
And preserves the previously saved progress
```

**Expected Result:** Invalid manual progress values are not saved.

#### AC-GOL-055 – Maintain Manual Progress Separately From Milestone Progress

**Scenario:** User records manual progress for a goal that also contains milestones.

**Acceptance Criteria:**

```gherkin
Given the user has a goal containing milestones
When the user records manual progress
Then the system maintains manual progress separately from milestone completion data
And does not unintentionally modify milestone completion states
```

**Expected Result:** Manual progress updates do not alter milestone records.

---

### 3.6.15 US-GOL-014 – View Current Goal Progress

**User Story:** As a registered user, I want to view the current progress of my goals so that I can understand how close I am to achieving them.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-056 – Display Current Goal Progress

**Scenario:** User views a goal's current progress.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal with recorded progress
When the user views the goal
Then the system displays its current progress
And identifies the applicable progress information
```

**Expected Result:** Current goal progress is displayed correctly.

#### AC-GOL-057 – Reflect Latest Progress Updates

**Scenario:** User views progress after updating a goal.

**Acceptance Criteria:**

```gherkin
Given the user has updated goal progress
When the user views the goal's progress
Then the system displays the latest saved progress
```

**Expected Result:** Progress information reflects the latest successful update.

#### AC-GOL-058 – Display Progress When No Progress Has Been Recorded

**Scenario:** User views a goal without recorded progress.

**Acceptance Criteria:**

```gherkin
Given the user has a goal without recorded progress
When the user views the goal
Then the system displays the appropriate initial or unavailable progress state
And does not present an unsupported progress value
```

**Expected Result:** Goals without recorded progress are represented appropriately.

#### AC-GOL-059 – Display Progress Using the Selected Tracking Method

**Scenario:** User views a goal with a selected progress calculation method.

**Acceptance Criteria:**

```gherkin
Given the user has selected a progress tracking method for a goal
When the user views the goal's progress
Then the system displays progress calculated using the selected method
And does not implicitly combine manual and milestone-based progress
```

**Expected Result:** Displayed progress follows the selected tracking method.

---

### 3.6.16 US-GOL-015 – Maintain Progress History

**User Story:** As a registered user, I want the system to maintain my goal progress history so that I can review how my progress has changed over time.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-060 – Record Successful Progress Updates in History

**Scenario:** User successfully updates goal progress.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal
When the user successfully updates its progress
Then the system records the progress update in the goal's history
And preserves the information needed to review the change
```

**Expected Result:** Successful progress updates are maintained in the goal's progress history.

#### AC-GOL-061 – Preserve Earlier Progress Records

**Scenario:** User records progress multiple times.

**Acceptance Criteria:**

```gherkin
Given the user has recorded progress updates over time
When the user records another valid progress update
Then the system maintains the new progress record
And preserves the earlier progress history
```

**Expected Result:** New progress updates do not unintentionally overwrite historical records.

#### AC-GOL-062 – Maintain History for Manual Progress Updates

**Scenario:** User updates manual goal progress.

**Acceptance Criteria:**

```gherkin
Given the goal uses manual progress tracking
When the user successfully records or updates manual progress
Then the system maintains the corresponding progress history
And preserves the sequence of recorded progress changes
```

**Expected Result:** Manual progress changes are reflected in progress history.

#### AC-GOL-063 – Maintain History for Milestone-Based Progress Changes

**Scenario:** User changes milestone completion and thereby changes goal progress.

**Acceptance Criteria:**

```gherkin
Given the goal uses milestone-based progress tracking
When a milestone completion change successfully changes goal progress
Then the system maintains the resulting progress history
And preserves earlier progress history
```

**Expected Result:** Milestone-based progress changes can be reviewed historically.

#### AC-GOL-064 – Avoid Recording Unsuccessful Progress Updates

**Scenario:** User submits an invalid progress update.

**Acceptance Criteria:**

```gherkin
Given the user is updating goal progress
When the submitted progress update fails validation
Then the system does not record the rejected value as a successful progress update
And preserves the existing valid progress history
```

**Expected Result:** Failed updates do not create misleading progress history entries.

---

### 3.6.17 US-GOL-016 – Calculate Progress Using Milestones or Manual Updates

**User Story:** As a registered user, I want goal progress to be calculated using milestones or manual updates so that I can choose a suitable way to track my goals.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-065 – Calculate Progress Using Milestone Completion

**Scenario:** User selects milestone-based progress.

**Acceptance Criteria:**

```gherkin
Given the goal has one or more milestones
And milestone-based progress tracking is selected
When the system calculates goal progress
Then the system calculates progress using completed milestones divided by total milestones
And converts the result into a percentage
```

**Expected Result:** Milestone-based progress is calculated using the approved formula:

`(Completed milestones / Total milestones) × 100`

#### AC-GOL-066 – Calculate Progress When No Milestones Exist

**Scenario:** User views milestone-based progress for a goal without milestones.

**Acceptance Criteria:**

```gherkin
Given the goal has no milestones
And milestone-based progress tracking is selected
When the system calculates goal progress
Then the system does not divide by zero
And displays an appropriate unavailable or not-applicable progress state
```

**Expected Result:** The system handles goals without milestones safely.

#### AC-GOL-067 – Calculate Progress Using Manual Updates

**Scenario:** User selects manual progress tracking.

**Acceptance Criteria:**

```gherkin
Given the user has selected manual progress tracking
When the user records a valid manual progress value
Then the system uses that value as the goal's current progress
And displays the recorded percentage
```

**Expected Result:** Manual progress is displayed according to the user's recorded value.

#### AC-GOL-068 – Use Only the Selected Progress Calculation Method

**Scenario:** Goal contains milestones and manual progress information.

**Acceptance Criteria:**

```gherkin
Given the goal has milestone information and manual progress information
When the system displays current goal progress
Then the system uses the selected progress calculation method
And does not automatically blend the two methods
```

**Expected Result:** The selected method determines the displayed progress.

#### AC-GOL-069 – Recalculate Milestone Progress When Milestones Change

**Scenario:** User adds, completes, reopens, or deletes a milestone.

**Acceptance Criteria:**

```gherkin
Given the goal uses milestone-based progress tracking
When a milestone is added, completed, reopened, or deleted
Then the system recalculates progress using the current milestone records
And displays the updated percentage
```

**Expected Result:** Milestone-based progress remains consistent with the current milestone records.

#### AC-GOL-070 – Maintain Progress Calculation Consistency

**Scenario:** User views progress in different goal views.

**Acceptance Criteria:**

```gherkin
Given the goal has a valid selected progress calculation method
When the user views its progress in different relevant application views
Then the system uses the same calculation method
And displays consistent progress information
```

**Expected Result:** Goal progress is consistent across relevant views.

---

### 3.6.18 US-GOL-017 – View Goals by Status

**User Story:** As a registered user, I want to view my goals organized by status so that I can understand which goals are not started, in progress, paused, completed, or cancelled.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-071 – Display Goals Organized by Status

**Scenario:** User reviews goals according to their statuses.

**Acceptance Criteria:**

```gherkin
Given the user has goals with different statuses
When the user opens the goal status overview
Then the system organizes goals according to their current statuses
And displays the relevant goals in the appropriate groups
```

**Expected Result:** Goals are organized according to their current statuses.

#### AC-GOL-072 – Display All Supported Status Groups

**Scenario:** User views the goal status overview.

**Acceptance Criteria:**

```gherkin
Given the user opens the goal status overview
When the system displays the status groups
Then the system supports Not Started, In Progress, Paused, Completed, and Cancelled
```

**Expected Result:** All approved goal statuses are supported in the overview.

#### AC-GOL-073 – Reflect Status Changes in the Overview

**Scenario:** User changes a goal's status.

**Acceptance Criteria:**

```gherkin
Given the user has a goal displayed in a status group
When the user successfully changes its status
Then the system removes it from the previous status group
And displays it in the appropriate updated status group
```

**Expected Result:** The overview reflects the latest saved goal status.

#### AC-GOL-074 – Display Empty Status Groups Appropriately

**Scenario:** User has no goals belonging to a particular status.

**Acceptance Criteria:**

```gherkin
Given the user has no goals belonging to a particular status
When the user views the goal status overview
Then the system displays an appropriate empty state for that status
And does not display unrelated goals in that group
```

**Expected Result:** Empty status groups are represented correctly.

---

### 3.6.19 US-GOL-018 – Review Progress History

**User Story:** As a registered user, I want to review my goal progress history so that I can understand how my progress has changed over time.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-075 – Successfully View Goal Progress History

**Scenario:** User opens a goal's progress history.

**Acceptance Criteria:**

```gherkin
Given the user has a goal with recorded progress history
When the user opens its progress history
Then the system retrieves the available historical progress records
And displays them for review
```

**Expected Result:** The user can review previously recorded progress.

#### AC-GOL-076 – Display Historical Progress Information

**Scenario:** User reviews an individual progress record.

**Acceptance Criteria:**

```gherkin
Given the user has recorded progress history
When the user reviews an individual history entry
Then the system displays its available progress information
And the associated record date or time
```

**Expected Result:** Historical progress information is displayed accurately.

#### AC-GOL-077 – Maintain Historical Order

**Scenario:** User reviews multiple progress records.

**Acceptance Criteria:**

```gherkin
Given the user has multiple progress history entries
When the user views the progress history
Then the system presents the entries in a consistent chronological order
And preserves the relationship between each entry and its recorded progress
```

**Expected Result:** Historical records can be reviewed in chronological order.

#### AC-GOL-078 – Display an Empty State When No Progress History Exists

**Scenario:** User opens progress history without any recorded updates.

**Acceptance Criteria:**

```gherkin
Given the user has no recorded progress history
When the user opens the progress history section
Then the system displays an appropriate empty state
And does not display fabricated historical records
```

**Expected Result:** An appropriate empty state is displayed.

#### AC-GOL-079 – Reflect Latest Progress History

**Scenario:** User reviews history after recording another progress update.

**Acceptance Criteria:**

```gherkin
Given the user has recorded a new successful progress update
When the user opens the progress history
Then the system includes the latest progress record
And preserves earlier history entries
```

**Expected Result:** Progress history reflects all successfully maintained progress updates.

---

### 3.6.20 US-GOL-019 – Identify Past-Target Goals

**User Story:** As a registered user, I want to identify goals whose target dates have passed so that I can review goals that may need attention.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-080 – Identify Goals With Passed Target Dates

**Scenario:** User has a goal whose target date has passed.

**Acceptance Criteria:**

```gherkin
Given the user has a goal with an assigned target date
And the target date has passed
And the goal is not Completed or Cancelled
When the user reviews their goals
Then the system identifies the goal as past-target
```

**Expected Result:** Goals with passed target dates are identified according to the approved rule.

#### AC-GOL-081 – Exclude Completed Goals From Past-Target Identification

**Scenario:** User has completed a goal after or before its target date.

**Acceptance Criteria:**

```gherkin
Given the user has a goal with a target date that has passed
And its status is Completed
When the user reviews past-target goals
Then the system does not identify the goal as past-target
```

**Expected Result:** Completed goals are excluded from past-target identification.

#### AC-GOL-082 – Exclude Cancelled Goals From Past-Target Identification

**Scenario:** User has cancelled a goal whose target date has passed.

**Acceptance Criteria:**

```gherkin
Given the user has a goal with a target date that has passed
And its status is Cancelled
When the user reviews past-target goals
Then the system does not identify the goal as past-target
```

**Expected Result:** Cancelled goals are excluded from past-target identification.

#### AC-GOL-083 – Do Not Identify Goals Without Passed Target Dates

**Scenario:** User has a goal with a future target date.

**Acceptance Criteria:**

```gherkin
Given the user has a goal with an assigned future target date
When the user reviews their goals
Then the system does not identify that goal as past-target
```

**Expected Result:** Goals with future target dates are not identified as past-target.

#### AC-GOL-084 – Update Past-Target Identification After Status Changes

**Scenario:** User changes the status of a past-target goal.

**Acceptance Criteria:**

```gherkin
Given the user has a past-target goal
When the user changes its status to Completed or Cancelled
Then the system removes it from the past-target classification
And reflects the updated status consistently
```

**Expected Result:** Past-target identification reflects the current goal status.

#### AC-GOL-085 – Update Past-Target Identification After Target-Date Changes

**Scenario:** User changes the target date of a goal.

**Acceptance Criteria:**

```gherkin
Given the user has an existing goal with a target date
When the user changes its target date
And saves the valid update
Then the system evaluates past-target identification using the latest target date
```

**Expected Result:** Past-target identification reflects the latest saved target date.

---

### 3.6.21 US-GOL-020 – Link Existing Tasks to Goals or Milestones

**User Story:** As a registered user, I want to link existing tasks to my goals or milestones so that I can connect my daily activities with my larger objectives.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-GOL-086 – Successfully Link an Existing Task to a Goal

**Scenario:** User links an existing task to a goal.

**Acceptance Criteria:**

```gherkin
Given the user has an existing task
And the user has an existing goal
When the user links the task to the selected goal
Then the system creates the task-goal relationship
And displays the linked task within the relevant goal context
```

**Expected Result:** The existing task is successfully linked to the selected goal.

#### AC-GOL-087 – Successfully Link an Existing Task to a Milestone

**Scenario:** User links an existing task to a milestone.

**Acceptance Criteria:**

```gherkin
Given the user has an existing task
And the user has an existing milestone
When the user links the task to the selected milestone
Then the system creates the task-milestone relationship
And displays the linked task within the relevant milestone context
```

**Expected Result:** The existing task is successfully linked to the selected milestone.

#### AC-GOL-088 – Reuse Existing Tasks Without Creating Duplicates

**Scenario:** User links an existing task to a goal or milestone.

**Acceptance Criteria:**

```gherkin
Given the user has an existing task
When the user links that task to a goal or milestone
Then the system uses the existing task record
And does not create another task solely for the relationship
```

**Expected Result:** Linking a task does not duplicate the task record.

#### AC-GOL-089 – Prevent Invalid Task Relationships

**Scenario:** User attempts to link an unavailable or unauthorized task.

**Acceptance Criteria:**

```gherkin
Given the selected task is unavailable or the user is not authorized to access it
When the user attempts to link the task to a goal or milestone
Then the system rejects the relationship
And does not create an invalid task relationship
```

**Expected Result:** Only valid and authorized tasks can be linked.

#### AC-GOL-090 – Navigate Between Goals, Milestones, and Linked Tasks

**Scenario:** User navigates through linked records.

**Acceptance Criteria:**

```gherkin
Given the user has a task linked to a goal or milestone
When the user opens the linked task or its associated goal or milestone
Then the system provides access to the related record
And maintains the correct relationship context
```

**Expected Result:** Users can navigate between linked records.

#### AC-GOL-091 – Maintain Independent Task Completion

**Scenario:** User changes a linked task's completion status.

**Acceptance Criteria:**

```gherkin
Given the user has a task linked to a goal or milestone
When the user changes the task's completion status
Then the system updates the task's completion status
And does not automatically change the goal's or milestone's status
```

**Expected Result:** Task completion remains independent of goal and milestone status.

#### AC-GOL-092 – Preserve Tasks When a Goal or Milestone Is Deleted

**Scenario:** User deletes a goal or milestone that has linked tasks.

**Acceptance Criteria:**

```gherkin
Given the user has tasks linked to a goal or milestone
When the user deletes that goal or milestone
Then the system removes the affected relationship
And preserves the independently maintained task records
And does not leave invalid active relationships
```

**Expected Result:** Deleting a goal or milestone does not unintentionally delete linked tasks.

#### AC-GOL-093 – Prevent Duplicate Task Relationships

**Scenario:** User attempts to link the same task to the same goal or milestone repeatedly.

**Acceptance Criteria:**

```gherkin
Given the task is already linked to the selected goal or milestone
When the user attempts to create the same relationship again
Then the system prevents an unintended duplicate relationship
And maintains the existing valid relationship
```

**Expected Result:** The same task-to-goal or task-to-milestone relationship is not duplicated.

---

### 3.6.22 Module-Level Business and Validation Rules

The following rules apply to the Goals & Planning module.

#### Goal Management Rules

1. Users must be able to create, view, edit, and delete goals.
2. Goals must contain their required information.
3. Invalid goal information must not be saved.
4. Updating a goal must preserve unchanged information.
5. Deleting a goal must not unintentionally delete independently maintained linked tasks.
6. Goal records must remain accessible according to their authorization rules.

#### Goal Date Rules

7. Goals must support start dates and target dates.
8. Optional dates may remain unassigned.
9. Invalid date information must not be saved.
10. Updating a goal date must update the relevant date information.
11. Past-target identification must use the latest saved target date.

#### Goal Category Rules

12. Goals must support the approved category functionality.
13. Users must be able to assign and update goal categories.
14. Goals without a category must remain accessible.
15. Goal category functionality has Should Have priority and is included in MVP.

#### Goal Status Rules

16. Supported goal statuses are:
    - Not Started
    - In Progress
    - Paused
    - Completed
    - Cancelled
17. Only supported status values may be saved.
18. Status updates must not unintentionally modify unrelated goal information.
19. Goal views must reflect the latest saved status.

#### Milestone Rules

20. Milestones must belong to valid parent goals.
21. Users must be able to create, view, edit, and delete milestones.
22. Milestone completion must be maintained independently for each milestone.
23. Updating one milestone must not unintentionally change other milestones.
24. Deleting a milestone must update milestone-based progress where applicable.

#### Progress Rules

25. Users must be able to record and update progress manually.
26. Users must be able to track progress using milestones.
27. The selected progress tracking method determines the displayed progress.
28. Manual and milestone-based progress must not be implicitly combined.
29. Milestone-based progress is calculated as:

`(Completed milestones / Total milestones) × 100`

30. The system must not divide by zero when a goal has no milestones.
31. A goal without applicable progress information must display an appropriate initial or unavailable state.
32. Progress must be recalculated when milestone records or completion states change, where milestone-based tracking is selected.
33. Successful progress changes must be maintained in progress history.
34. Invalid progress updates must not create misleading history records.
35. Progress must remain consistent across relevant goal views.

#### Past-Target Rules

36. A goal is past-target when its target date has passed and its status is neither Completed nor Cancelled.
37. Completed goals must not be identified as past-target.
38. Cancelled goals must not be identified as past-target.
39. Goals without passed target dates must not be identified as past-target.
40. Changes to target dates and statuses must be reflected in past-target identification.

#### Task Integration Rules

41. Users must be able to link existing tasks to goals and milestones.
42. Linking must reuse existing task records.
43. Duplicate relationships must be prevented.
44. Task completion must remain independent of goal and milestone status.
45. Deleting a linked goal or milestone must remove the relevant relationship without unintentionally deleting the task.
46. Only valid and authorized records may be linked.

---

### 3.6.23 Error and Feedback Requirements

| Scenario | Expected Feedback |
|---|---|
| Successful goal creation | Confirmation that the goal was created. |
| Missing required goal information | Identification of missing information. |
| Invalid goal information | Identification of the applicable validation issue. |
| Successful goal update | Confirmation that the goal was updated. |
| Invalid goal update | Explanation of the applicable validation issue. |
| Successful goal deletion | Confirmation that the goal was deleted. |
| Cancelled goal deletion | Indication that the goal was not deleted. |
| No saved goals | Appropriate empty-state information. |
| Invalid goal date | Identification of the applicable date validation issue. |
| Successful category assignment | Confirmation that the category was assigned. |
| Invalid goal status | Identification of the unsupported status. |
| Successful milestone creation | Confirmation that the milestone was created. |
| Milestone without valid parent goal | Appropriate validation feedback. |
| No milestones | Appropriate empty-state information. |
| Successful milestone update | Confirmation that the milestone was updated. |
| Successful milestone deletion | Confirmation that the milestone was deleted. |
| Cancelled milestone deletion | Indication that the milestone was not deleted. |
| Successful milestone completion update | Confirmation of the updated completion status. |
| Invalid progress value | Identification of the applicable progress validation issue. |
| No milestone-based progress available | Appropriate unavailable or not-applicable state. |
| No progress history | Appropriate empty-state information. |
| Past-target goal identified | Clear indication that the target date has passed. |
| Invalid task relationship | Explanation that the requested relationship cannot be created. |
| Duplicate task relationship | Indication that the relationship already exists. |
| Linked task unavailable | Appropriate feedback without creating an invalid relationship. |
| Failed operation | Appropriate feedback without falsely reporting success. |

Exact user-facing message wording must be finalized during UI and detailed feature design.

### 3.6.24 Section Summary

This section defines detailed acceptance criteria for all 20 Goals & Planning user stories.

The criteria cover goal management, goal dates, categories, status management, milestones, milestone completion, manual and milestone-based progress, progress history, past-target identification, and integration with existing tasks.

**Acceptance Criteria Count:** 93

**User Stories Covered:** 20

**Priority Distribution:**
- Must Have: 19 user stories.
- Should Have: 1 user story (US-GOL-006).
- Could Have: 0 user stories.

**Release Scope:**
- MVP: 20 user stories.
- Future: 0 user stories.

All acceptance criteria are identified using the `AC-GOL` prefix and reference their corresponding User Story IDs.
