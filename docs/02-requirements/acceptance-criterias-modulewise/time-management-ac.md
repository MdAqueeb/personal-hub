## 3.4 Time Management

### 3.4.1 Module Overview

The Time Management module allows registered users to plan their activities, schedule events, configure reminders, track actual time spent, and review their time records.

It distinguishes between scheduled time and actual recorded time so that users can compare their plans with the time they actually spend.

The acceptance criteria cover:

- Creating, viewing, editing, and deleting scheduled activities.
- Assigning activity dates and start times.
- Setting activity end times or durations.
- Viewing daily and monthly calendars.
- Selecting calendar dates to view or schedule activities.
- Selecting specific times and time ranges.
- Identifying upcoming and past activities.
- Configuring and receiving reminders.
- Selecting reminder notification times.
- Starting, pausing, resuming, and stopping timers.
- Recording actual duration using timers.
- Associating recorded time with activities.
- Maintaining and reviewing time-tracking session history.
- Manually recording, editing, and deleting time entries.
- Viewing daily scheduled activity summaries.
- Reviewing recorded time over selected periods and date ranges.

### 3.4.2 US-TIM-001 – Create Scheduled Activity

**User Story:** As a registered user, I want to create a scheduled activity so that I can plan activities that I intend to perform.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-001 – Successfully Create a Scheduled Activity

**Scenario:** User creates an activity using valid information.

**Preconditions:**
- User is authenticated.
- Time Management is available.

**Acceptance Criteria:**

```gherkin
Given the user is accessing Time Management
When the user enters valid activity information
And submits the activity
Then the system validates the submitted information
And saves the scheduled activity successfully
And makes it available in the activity list and calendar
```

**Expected Result:** The scheduled activity is created successfully.

#### AC-TIM-002 – Prevent Activity Creation with Missing Required Information

**Scenario:** User submits an activity without required information.

**Acceptance Criteria:**

```gherkin
Given the user is creating a scheduled activity
When the user leaves one or more required fields empty
And attempts to save the activity
Then the system prevents the activity from being saved
And identifies the missing required information
```

**Expected Result:** Incomplete scheduled activities cannot be saved.

#### AC-TIM-003 – Preserve Scheduled Activity Information

**Scenario:** User creates an activity with valid required and optional information.

**Acceptance Criteria:**

```gherkin
Given the user is creating a scheduled activity
When the user provides valid activity information
And saves the activity
Then the system stores the submitted information correctly
And displays the saved information when the activity is viewed
```

**Expected Result:** Scheduled activity information is retained correctly.

---

### 3.4.3 US-TIM-002 – View Scheduled Activities

**User Story:** As a registered user, I want to view my scheduled activities so that I can review my planned activities.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-004 – Successfully View Scheduled Activities

**Scenario:** User views existing scheduled activities.

**Acceptance Criteria:**

```gherkin
Given the user has scheduled activities
When the user opens the scheduled activity list
Then the system retrieves and displays the user's activities
And displays their available scheduling information
```

**Expected Result:** The user can review saved scheduled activities.

#### AC-TIM-005 – Display an Empty State When No Activities Exist

**Scenario:** User has not created scheduled activities.

**Acceptance Criteria:**

```gherkin
Given the user has no scheduled activities
When the user opens the activity list
Then the system displays an appropriate empty state
And does not display fabricated activity information
```

**Expected Result:** An appropriate empty state is displayed.

#### AC-TIM-006 – Display Updated Scheduled Activity Information

**Scenario:** User views activities after modifying an activity.

**Acceptance Criteria:**

```gherkin
Given the user has updated a scheduled activity
When the user views the activity list
Then the system displays the latest saved activity information
```

**Expected Result:** The activity list reflects saved changes.

---

### 3.4.4 US-TIM-003 – Edit Scheduled Activities

**User Story:** As a registered user, I want to edit my scheduled activities so that I can update their information when my plans change.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-007 – Successfully Update a Scheduled Activity

**Scenario:** User updates an existing activity.

**Acceptance Criteria:**

```gherkin
Given the user has an existing scheduled activity
When the user changes its editable information
And saves the changes using valid values
Then the system updates the existing activity
And displays the updated information
```

**Expected Result:** The scheduled activity is updated successfully.

#### AC-TIM-008 – Reject Invalid Scheduled Activity Updates

**Scenario:** User submits invalid or incomplete activity information.

**Acceptance Criteria:**

```gherkin
Given the user is editing a scheduled activity
When the user submits invalid or incomplete information
Then the system rejects the invalid update
And identifies the applicable validation errors
And preserves the previously saved activity information
```

**Expected Result:** Invalid updates do not overwrite valid saved information.

#### AC-TIM-009 – Handle Updates to Unavailable Activities

**Scenario:** User attempts to update an activity that does not exist or is unavailable.

**Acceptance Criteria:**

```gherkin
Given the requested scheduled activity is unavailable
When the user attempts to update it
Then the system rejects the update
And provides appropriate feedback
```

**Expected Result:** An unavailable activity cannot be updated.

---

### 3.4.5 US-TIM-004 – Delete Scheduled Activities

**User Story:** As a registered user, I want to delete scheduled activities so that I can remove activities that are no longer part of my plans.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-010 – Successfully Delete a Scheduled Activity

**Scenario:** User deletes an existing scheduled activity.

**Acceptance Criteria:**

```gherkin
Given the user has an existing scheduled activity
When the user confirms the deletion
Then the system deletes the selected activity
And removes it from the active activity list and calendar
```

**Expected Result:** The selected activity is deleted successfully.

#### AC-TIM-011 – Cancel Scheduled Activity Deletion

**Scenario:** User cancels the deletion operation.

**Acceptance Criteria:**

```gherkin
Given the user has selected an activity for deletion
When the user cancels the deletion operation
Then the system does not delete the activity
And preserves its existing information
```

**Expected Result:** Cancelling deletion preserves the activity.

#### AC-TIM-012 – Handle Deletion of an Unavailable Activity

**Scenario:** User attempts to delete an unavailable activity.

**Acceptance Criteria:**

```gherkin
Given the requested activity is unavailable
When the user attempts to delete it
Then the system handles the request appropriately
And does not falsely report successful deletion
```

**Expected Result:** The unsuccessful deletion operation is communicated appropriately.

---

### 3.4.6 US-TIM-005 – Assign Date and Start Time

**User Story:** As a registered user, I want to assign a date and start time to a scheduled activity so that I can specify when the activity is planned to begin.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-013 – Successfully Assign Activity Date and Start Time

**Scenario:** User assigns a valid date and start time.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a scheduled activity
When the user selects a valid activity date and start time
And saves the activity
Then the system stores the selected date and start time
And displays the saved scheduling information
```

**Expected Result:** The selected date and start time are saved correctly.

#### AC-TIM-014 – Update Activity Date and Start Time

**Scenario:** User changes an existing activity's date or start time.

**Acceptance Criteria:**

```gherkin
Given the user has an existing scheduled activity
When the user changes its date or start time
And saves the valid changes
Then the system updates the scheduling information
And displays the updated date and start time
```

**Expected Result:** The activity reflects the latest saved scheduling information.

#### AC-TIM-015 – Prevent Saving Without Required Scheduling Information

**Scenario:** User attempts to save an activity without its required date or start time.

**Acceptance Criteria:**

```gherkin
Given the user is creating a scheduled activity
When the user does not provide a required date or start time
And attempts to save the activity
Then the system prevents the activity from being saved
And identifies the missing scheduling information
```

**Expected Result:** Required scheduling information must be provided.

---

### 3.4.7 US-TIM-006 – Set End Time or Duration

**User Story:** As a registered user, I want to set an end time or duration for my scheduled activities so that I can define how long an activity is expected to take.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-016 – Assign an Activity End Time

**Scenario:** User specifies an activity end time.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a scheduled activity
When the user provides a valid end time
And saves the activity
Then the system stores the selected end time
And makes the scheduled time range available for review
```

**Expected Result:** The selected end time is saved correctly.

#### AC-TIM-017 – Assign an Activity Duration

**Scenario:** User specifies an activity duration.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a scheduled activity
When the user provides a valid duration
And saves the activity
Then the system stores the specified duration
And makes the scheduled duration available for review
```

**Expected Result:** The specified activity duration is saved correctly.

#### AC-TIM-018 – Calculate Duration from Start and End Times

**Scenario:** User specifies both start and end times.

**Acceptance Criteria:**

```gherkin
Given the user has provided a valid start time and end time
When the system processes the scheduled activity
Then the system determines the scheduled duration from those times
And displays the correct scheduled duration
```

**Expected Result:** The calculated duration corresponds to the scheduled time range.

#### AC-TIM-019 – Reject an Invalid Activity Time Range

**Scenario:** User specifies an invalid time range.

**Acceptance Criteria:**

```gherkin
Given the user is configuring an activity time range
When the user provides an end time that does not produce a valid activity duration
Then the system rejects the invalid time range
And identifies the applicable validation issue
```

**Expected Result:** Invalid activity time ranges are not saved.

---

### 3.4.8 US-TIM-007 – Daily and Monthly Calendar Views

**User Story:** As a registered user, I want to view my scheduled activities in daily and monthly calendar views so that I can understand my schedule at different levels.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-020 – Display Daily Calendar View

**Scenario:** User opens the daily calendar.

**Acceptance Criteria:**

```gherkin
Given the user has scheduled activities
When the user selects the daily calendar view
Then the system displays the selected day's schedule
And shows the activities scheduled for that day
```

**Expected Result:** The daily calendar displays activities for the selected date.

#### AC-TIM-021 – Display Monthly Calendar View

**Scenario:** User opens the monthly calendar.

**Acceptance Criteria:**

```gherkin
Given the user has scheduled activities
When the user selects the monthly calendar view
Then the system displays the selected month
And identifies dates containing scheduled activities
```

**Expected Result:** The monthly calendar provides an overview of scheduled activities.

#### AC-TIM-022 – Display the Correct Activities in Each Calendar View

**Scenario:** User switches between daily and monthly views.

**Acceptance Criteria:**

```gherkin
Given the user has activities scheduled across different dates
When the user switches between daily and monthly calendar views
Then the system displays activities relevant to the selected view
And does not incorrectly associate activities with other dates
```

**Expected Result:** Calendar views remain consistent with saved activity dates.

#### AC-TIM-023 – Display an Empty Calendar State

**Scenario:** User has no scheduled activities for the selected date or month.

**Acceptance Criteria:**

```gherkin
Given the selected date or month contains no scheduled activities
When the user opens the calendar view
Then the system displays the calendar without fabricated activities
And provides an appropriate empty-state indication where applicable
```

**Expected Result:** Dates without activities are displayed correctly.

---

### 3.4.9 US-TIM-008 – Select Calendar Date to View or Schedule Activities

**User Story:** As a registered user, I want to select a date in the calendar so that I can view activities for that date or schedule a new activity.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-024 – Select a Calendar Date

**Scenario:** User selects a date in the calendar.

**Acceptance Criteria:**

```gherkin
Given the user is viewing the calendar
When the user selects a calendar date
Then the system identifies the selected date
And displays the activities associated with that date
```

**Expected Result:** The selected date is correctly identified and its activities are displayed.

#### AC-TIM-025 – Schedule an Activity for the Selected Date

**Scenario:** User creates an activity after selecting a calendar date.

**Acceptance Criteria:**

```gherkin
Given the user has selected a calendar date
When the user initiates activity creation
Then the system uses the selected date as the activity date
And allows the user to provide the remaining required information
```

**Expected Result:** The selected calendar date is used when creating the activity.

#### AC-TIM-026 – Change the Selected Calendar Date

**Scenario:** User selects another calendar date.

**Acceptance Criteria:**

```gherkin
Given the user has selected a calendar date
When the user selects another date
Then the system updates the selected date
And displays activities associated with the newly selected date
```

**Expected Result:** Calendar information reflects the currently selected date.

---

### 3.4.10 US-TIM-009 – Select Time or Time Range

**User Story:** As a registered user, I want to select a time or time range when scheduling an activity so that I can define when an activity is expected to take place.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-027 – Select an Activity Start Time

**Scenario:** User selects a start time.

**Acceptance Criteria:**

```gherkin
Given the user is scheduling an activity
When the user selects an available start time
Then the system records the selected start time
And displays it in the activity scheduling information
```

**Expected Result:** The selected start time is correctly retained.

#### AC-TIM-028 – Select an Activity Time Range

**Scenario:** User selects a start and end time.

**Acceptance Criteria:**

```gherkin
Given the user is scheduling an activity
When the user selects a valid start and end time
Then the system records the selected time range
And makes the range available for review
```

**Expected Result:** The selected time range is saved correctly.

#### AC-TIM-029 – Reject an Invalid Time Selection

**Scenario:** User selects an invalid time or time range.

**Acceptance Criteria:**

```gherkin
Given the user is selecting an activity time or time range
When the selected values do not form a valid scheduling configuration
Then the system rejects the invalid selection
And identifies the applicable validation issue
```

**Expected Result:** Invalid time selections are not accepted.

---

### 3.4.11 US-TIM-010 – Identify Upcoming and Past Activities

**User Story:** As a registered user, I want to identify upcoming and past activities so that I can understand which activities are still ahead and which scheduled times have already passed.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-030 – Identify Upcoming Activities

**Scenario:** User views activities scheduled for future dates or times.

**Acceptance Criteria:**

```gherkin
Given the user has activities scheduled for future dates or times
When the user views the activity list or calendar
Then the system identifies those activities as upcoming
```

**Expected Result:** Upcoming activities are correctly identified.

#### AC-TIM-031 – Identify Past Activities

**Scenario:** User views activities whose scheduled times have passed.

**Acceptance Criteria:**

```gherkin
Given the user has activities with scheduled times that have passed
When the user views the activity list or calendar
Then the system identifies those activities as past activities
```

**Expected Result:** Past activities are correctly identified.

#### AC-TIM-032 – Update Activity Classification as Time Changes

**Scenario:** A scheduled activity changes from upcoming to past as time passes.

**Acceptance Criteria:**

```gherkin
Given an activity is scheduled for a future time
When its scheduled time passes
And the user views the activity information
Then the system reflects the activity's current temporal classification
```

**Expected Result:** Activity classification reflects the current date and time.

**Note:** Upcoming and past are time-based classifications. They do not independently establish whether an activity was actually completed.

---

### 3.4.12 US-TIM-011 – Configure Reminders

**User Story:** As a registered user, I want to configure reminders for scheduled activities so that I can receive notifications before activities begin.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-033 – Enable a Reminder for an Activity

**Scenario:** User enables a reminder.

**Acceptance Criteria:**

```gherkin
Given the user is creating or editing a scheduled activity
When the user enables a reminder
And saves the activity
Then the system stores the reminder configuration
And associates it with the scheduled activity
```

**Expected Result:** The reminder configuration is saved successfully.

#### AC-TIM-034 – Disable an Activity Reminder

**Scenario:** User disables an existing reminder.

**Acceptance Criteria:**

```gherkin
Given the user has an activity with a configured reminder
When the user disables the reminder
And saves the changes
Then the system updates the reminder configuration
And does not schedule the disabled reminder
```

**Expected Result:** Disabled reminders are not scheduled for delivery.

#### AC-TIM-035 – Update Reminder Configuration

**Scenario:** User changes an activity's reminder settings.

**Acceptance Criteria:**

```gherkin
Given the user has an existing reminder configuration
When the user changes the reminder settings
And saves the valid configuration
Then the system updates the reminder settings
And uses the latest saved configuration
```

**Expected Result:** The latest reminder configuration is retained.

#### AC-TIM-036 – Prevent Reminder Configuration for Invalid Scheduling Information

**Scenario:** User configures a reminder without valid activity scheduling information.

**Acceptance Criteria:**

```gherkin
Given the user is configuring an activity reminder
When the activity does not have valid scheduling information
Then the system does not save an invalid reminder configuration
And identifies the required scheduling information
```

**Expected Result:** Reminders must be associated with valid scheduled activities.

---

### 3.4.13 US-TIM-012 – Receive Reminder Notifications

**User Story:** As a registered user, I want to receive reminders for my scheduled activities so that I am notified when an activity is approaching.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-037 – Deliver a Reminder at the Configured Time

**Scenario:** A configured reminder reaches its scheduled delivery time.

**Acceptance Criteria:**

```gherkin
Given the user has an activity with an enabled reminder
And the reminder has a valid scheduled delivery time
When the scheduled reminder time is reached
Then the system initiates the configured reminder notification
And associates the notification with the correct activity
```

**Expected Result:** The reminder is triggered for the correct activity at the configured time.

#### AC-TIM-038 – Do Not Deliver Disabled Reminders

**Scenario:** The user disables an activity reminder.

**Acceptance Criteria:**

```gherkin
Given the user has disabled an activity reminder
When the previously configured reminder time is reached
Then the system does not initiate that disabled reminder
```

**Expected Result:** Disabled reminders are not triggered.

#### AC-TIM-039 – Do Not Trigger a Reminder for a Deleted Activity

**Scenario:** User deletes an activity that had a configured reminder.

**Acceptance Criteria:**

```gherkin
Given the user has deleted an activity with a configured reminder
When the previously scheduled reminder time is reached
Then the system does not initiate a reminder for the deleted activity
```

**Expected Result:** Deleted activities do not produce active reminders.

#### AC-TIM-040 – Handle Reminder Delivery Failure

**Scenario:** A reminder cannot be delivered.

**Acceptance Criteria:**

```gherkin
Given a valid reminder has reached its scheduled delivery time
When the notification delivery process fails
Then the system handles the delivery failure appropriately
And does not falsely report successful notification delivery
```

**Expected Result:** Reminder delivery failures are handled without falsely reporting success.

---

### 3.4.14 US-TIM-013 – Select Reminder Time

**User Story:** As a registered user, I want to select when a reminder should be delivered so that I can receive notifications at a suitable time before an activity begins.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-041 – Display Available Reminder Time Options

**Scenario:** User configures reminder timing.

**Acceptance Criteria:**

```gherkin
Given the user is configuring a reminder for a scheduled activity
When the user accesses reminder timing options
Then the system displays the approved reminder time options
```

**Expected Result:** Available options include at activity start, 5 minutes before, 10 minutes before, 15 minutes before, and a custom time.

#### AC-TIM-042 – Select a Predefined Reminder Time

**Scenario:** User selects a predefined reminder option.

**Acceptance Criteria:**

```gherkin
Given the user is configuring a reminder
When the user selects an available predefined reminder option
And saves the reminder
Then the system stores the selected reminder timing
And calculates the reminder delivery time relative to the activity start time
```

**Expected Result:** The selected predefined reminder timing is saved correctly.

#### AC-TIM-043 – Configure a Custom Reminder Time

**Scenario:** User selects a custom reminder time.

**Acceptance Criteria:**

```gherkin
Given the user is configuring a reminder
When the user selects the custom reminder option
And provides a valid custom reminder time
And saves the configuration
Then the system stores the custom reminder timing
And uses it when scheduling the reminder
```

**Expected Result:** The custom reminder timing is saved and used correctly.

#### AC-TIM-044 – Reject Invalid Custom Reminder Timing

**Scenario:** User submits an invalid custom reminder time.

**Acceptance Criteria:**

```gherkin
Given the user is configuring a custom reminder
When the submitted reminder timing is invalid
Then the system rejects the invalid configuration
And identifies the applicable validation issue
```

**Expected Result:** Invalid custom reminder timing is not saved.

---

### 3.4.15 US-TIM-014 – Start, Pause, Resume, and Stop Timer

**User Story:** As a registered user, I want to start, pause, resume, and stop a timer so that I can measure the time I spend on activities.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-045 – Start a Timer

**Scenario:** User starts time tracking.

**Acceptance Criteria:**

```gherkin
Given the user is accessing the timer functionality
When the user starts the timer
Then the system begins recording elapsed time
And displays the active timer state
```

**Expected Result:** The timer starts successfully.

#### AC-TIM-046 – Pause an Active Timer

**Scenario:** User pauses an active timer.

**Acceptance Criteria:**

```gherkin
Given the timer is running
When the user pauses the timer
Then the system pauses time tracking
And preserves the recorded elapsed duration
And excludes the paused interval from recorded active time
```

**Expected Result:** Paused time is excluded from actual recorded duration.

#### AC-TIM-047 – Resume a Paused Timer

**Scenario:** User resumes a paused timer.

**Acceptance Criteria:**

```gherkin
Given the timer is paused
When the user resumes the timer
Then the system continues recording elapsed active time
And retains the previously recorded duration
```

**Expected Result:** The timer resumes without losing previously recorded time.

#### AC-TIM-048 – Stop a Running Timer

**Scenario:** User stops an active timer.

**Acceptance Criteria:**

```gherkin
Given the timer is running
When the user stops the timer
Then the system stops time tracking
And finalizes the recorded active duration
```

**Expected Result:** The timer stops and its actual duration is finalized.

#### AC-TIM-049 – Stop a Paused Timer

**Scenario:** User stops a paused timer.

**Acceptance Criteria:**

```gherkin
Given the timer is paused
When the user stops the timer
Then the system finalizes the previously recorded active duration
And does not include the paused interval
```

**Expected Result:** The finalized duration excludes paused time.

#### AC-TIM-050 – Prevent Invalid Timer State Transitions

**Scenario:** User attempts an unsupported timer operation.

**Acceptance Criteria:**

```gherkin
Given the timer is not in a state that supports the requested operation
When the user attempts an invalid timer operation
Then the system prevents the unsupported transition
And preserves the timer's valid current state
```

**Expected Result:** Timer operations respect valid timer states.

---

### 3.4.16 US-TIM-015 – Record Actual Duration Using Timer

**User Story:** As a registered user, I want to record actual duration using a timer so that I can maintain an accurate record of the time I spend.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-051 – Record Actual Duration After Stopping a Timer

**Scenario:** User stops a timer after tracking time.

**Acceptance Criteria:**

```gherkin
Given the user has started a timer
When the user stops the timer
Then the system calculates the actual active duration
And saves the resulting time record
```

**Expected Result:** The actual tracked duration is recorded.

#### AC-TIM-052 – Exclude Paused Time from Actual Duration

**Scenario:** User pauses and resumes a timer during a tracking session.

**Acceptance Criteria:**

```gherkin
Given the user has tracked time using a timer
And the timer has been paused for one or more intervals
When the user stops the timer
Then the system excludes paused intervals from actual duration
And records only active tracked time
```

**Expected Result:** Actual duration includes active tracking time only.

#### AC-TIM-053 – Preserve Recorded Duration During Timer Operations

**Scenario:** User pauses and resumes an active session.

**Acceptance Criteria:**

```gherkin
Given the timer has already recorded active time
When the user pauses and subsequently resumes the timer
Then the system retains previously recorded active duration
And continues tracking additional active time
```

**Expected Result:** Timer operations do not unintentionally reset accumulated active time.

#### AC-TIM-054 – Maintain a Valid Record When Timer Stops

**Scenario:** User completes a timer session.

**Acceptance Criteria:**

```gherkin
Given the user has completed a timer session
When the system saves the resulting time record
Then the system maintains the recorded duration
And makes the record available in time-tracking history
```

**Expected Result:** Completed timer sessions are available for historical review.

---

### 3.4.17 US-TIM-016 – Associate Recorded Time With Activity

**User Story:** As a registered user, I want to associate recorded time with a scheduled activity so that I can understand how much time I actually spent on that activity.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-055 – Associate a Timer Session With an Existing Activity

**Scenario:** User associates tracked time with an existing scheduled activity.

**Acceptance Criteria:**

```gherkin
Given the user has an existing scheduled activity
And the user has a recorded timer session
When the user associates the time record with the activity
Then the system stores the relationship
And makes the recorded time available when reviewing the activity
```

**Expected Result:** The time record is associated with the correct activity.

#### AC-TIM-056 – View Actual Time Associated With an Activity

**Scenario:** User reviews an activity with associated time records.

**Acceptance Criteria:**

```gherkin
Given the user has one or more time records associated with an activity
When the user views the activity's time information
Then the system displays the associated actual time records
And distinguishes actual recorded time from scheduled duration
```

**Expected Result:** Scheduled and actual time information remain distinguishable.

#### AC-TIM-057 – Allow Time Tracking Without an Activity Association

**Scenario:** User tracks time without selecting a scheduled activity.

**Acceptance Criteria:**

```gherkin
Given the user wants to track time without associating it with an activity
When the user starts and completes a timer session
Then the system allows the time record to be saved without an activity association
And makes the record available in time-tracking history
```

**Expected Result:** Activity association is optional for time tracking.

#### AC-TIM-058 – Maintain Correct Activity Association

**Scenario:** User reviews a time record associated with an activity.

**Acceptance Criteria:**

```gherkin
Given a recorded time entry is associated with a scheduled activity
When the user reviews the time entry or activity information
Then the system identifies the correct associated activity
And does not associate the time entry with an unrelated activity
```

**Expected Result:** Time records maintain correct activity relationships.

---

### 3.4.18 US-TIM-017 – Maintain Time-Tracking Session History

**User Story:** As a registered user, I want the system to maintain time-tracking session history so that I can review the time I have recorded over time.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-059 – Save Completed Timer Sessions in History

**Scenario:** User completes a timer session.

**Acceptance Criteria:**

```gherkin
Given the user has completed a timer session
When the timer session is finalized
Then the system stores the time-tracking record
And maintains it for historical review
```

**Expected Result:** Completed timer sessions are retained in history.

#### AC-TIM-060 – Maintain Separate Timer Session Records

**Scenario:** User completes multiple timer sessions.

**Acceptance Criteria:**

```gherkin
Given the user has completed multiple timer sessions
When the system maintains time-tracking history
Then the system preserves each session as a separate record
And maintains its corresponding recorded duration
```

**Expected Result:** Separate sessions are not incorrectly combined into one record.

#### AC-TIM-061 – Maintain Session Date and Duration Information

**Scenario:** User reviews saved timer sessions.

**Acceptance Criteria:**

```gherkin
Given the user has saved timer sessions
When the system retrieves time-tracking history
Then each available session displays its recorded date and actual duration
```

**Expected Result:** Historical sessions retain their relevant date and duration information.

---

### 3.4.19 US-TIM-018 – View Time-Tracking Session History

**User Story:** As a registered user, I want to view my time-tracking session history so that I can review previously recorded time.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-062 – Successfully View Time-Tracking History

**Scenario:** User views recorded timer sessions.

**Acceptance Criteria:**

```gherkin
Given the user has recorded timer sessions
When the user opens time-tracking history
Then the system retrieves and displays the user's recorded sessions
And displays their available date and duration information
```

**Expected Result:** The user can review recorded timer sessions.

#### AC-TIM-063 – Display Time-Tracking Sessions Chronologically

**Scenario:** User reviews sessions recorded on different dates.

**Acceptance Criteria:**

```gherkin
Given the user has multiple recorded timer sessions
When the user views time-tracking history
Then the system displays sessions in chronological order
```

**Expected Result:** Time-tracking history follows the approved chronological display order.

#### AC-TIM-064 – Display an Empty State When No Timer Sessions Exist

**Scenario:** User has no completed timer sessions.

**Acceptance Criteria:**

```gherkin
Given the user has no saved timer sessions
When the user opens time-tracking history
Then the system displays an appropriate empty state
And does not display fabricated time records
```

**Expected Result:** An appropriate empty state is displayed.

---

### 3.4.20 US-TIM-019 – Manually Record Time

**User Story:** As a registered user, I want to manually record time so that I can maintain time records even when I do not use the timer.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-065 – Successfully Create a Manual Time Entry

**Scenario:** User records time manually.

**Acceptance Criteria:**

```gherkin
Given the user is accessing time tracking
When the user enters valid manual time information
And submits the time entry
Then the system validates the submitted information
And saves the manual time record successfully
And makes it available in time history
```

**Expected Result:** The manual time entry is saved successfully.

#### AC-TIM-066 – Prevent Manual Time Entry with Missing Required Information

**Scenario:** User submits a manual entry without required information.

**Acceptance Criteria:**

```gherkin
Given the user is recording time manually
When the user leaves one or more required fields empty
And attempts to save the entry
Then the system prevents the entry from being saved
And identifies the missing required information
```

**Expected Result:** Incomplete manual time entries cannot be saved.

#### AC-TIM-067 – Reject Invalid Manual Duration

**Scenario:** User enters an invalid duration.

**Acceptance Criteria:**

```gherkin
Given the user is recording time manually
When the user enters a duration that is invalid
Then the system rejects the invalid duration
And identifies the applicable validation issue
And does not save the invalid entry
```

**Expected Result:** Invalid manual durations are rejected.

#### AC-TIM-068 – Associate a Manual Time Entry With an Activity

**Scenario:** User associates manually recorded time with a scheduled activity.

**Acceptance Criteria:**

```gherkin
Given the user is recording time manually
And has an existing scheduled activity
When the user associates the manual entry with that activity
And saves the valid entry
Then the system stores the association
And makes the recorded time available when reviewing the activity
```

**Expected Result:** Manual time entries can be associated with existing activities.

#### AC-TIM-069 – Allow Manual Time Entry Without an Activity Association

**Scenario:** User records time without selecting an activity.

**Acceptance Criteria:**

```gherkin
Given the user is recording time manually
When the user does not select an activity
And provides all other required information
Then the system allows the time entry to be saved
And does not require an activity association
```

**Expected Result:** Manual time tracking can exist independently of scheduled activities.

---

### 3.4.21 US-TIM-020 – Edit Manual Time Entries

**User Story:** As a registered user, I want to edit manual time entries so that I can correct or update previously recorded time information.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-070 – Successfully Update a Manual Time Entry

**Scenario:** User updates an existing manual time entry.

**Acceptance Criteria:**

```gherkin
Given the user has an existing manual time entry
When the user changes its editable information
And saves the changes using valid values
Then the system updates the existing entry
And displays the updated information
```

**Expected Result:** The manual time entry is updated successfully.

#### AC-TIM-071 – Reject Invalid Manual Time Entry Updates

**Scenario:** User submits invalid information while editing an entry.

**Acceptance Criteria:**

```gherkin
Given the user is editing a manual time entry
When the user submits invalid or incomplete information
Then the system rejects the update
And identifies the applicable validation errors
And preserves the previously saved entry
```

**Expected Result:** Invalid updates do not overwrite valid saved information.

#### AC-TIM-072 – Handle Updates to Unavailable Manual Entries

**Scenario:** User attempts to update an unavailable manual time entry.

**Acceptance Criteria:**

```gherkin
Given the requested manual time entry is unavailable
When the user attempts to update it
Then the system rejects the update
And provides appropriate feedback
```

**Expected Result:** An unavailable manual entry cannot be updated.

#### AC-TIM-073 – Update Affected Time Summaries After Editing

**Scenario:** User changes a manual entry's date or duration.

**Acceptance Criteria:**

```gherkin
Given the user has an existing manual time entry
When the user updates its date or recorded duration
And saves the valid changes
Then the system updates the affected time summaries
And reflects the latest saved time information
```

**Expected Result:** Time summaries remain consistent with the updated entry.

---

### 3.4.22 US-TIM-021 – Delete Manual Time Entries

**User Story:** As a registered user, I want to delete manual time entries so that I can remove incorrect or unwanted time records.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-074 – Successfully Delete a Manual Time Entry

**Scenario:** User deletes a manual time entry.

**Acceptance Criteria:**

```gherkin
Given the user has an existing manual time entry
When the user confirms the deletion
Then the system deletes the selected entry
And removes it from active time-tracking history
And updates affected time summaries
```

**Expected Result:** The selected manual time entry is deleted successfully.

#### AC-TIM-075 – Cancel Manual Time Entry Deletion

**Scenario:** User cancels the deletion operation.

**Acceptance Criteria:**

```gherkin
Given the user has selected a manual time entry for deletion
When the user cancels the deletion operation
Then the system does not delete the entry
And preserves its existing information
```

**Expected Result:** Cancelling deletion preserves the entry.

#### AC-TIM-076 – Handle Deletion of an Unavailable Manual Entry

**Scenario:** User attempts to delete an unavailable manual time entry.

**Acceptance Criteria:**

```gherkin
Given the requested manual time entry is unavailable
When the user attempts to delete it
Then the system handles the request appropriately
And does not falsely report successful deletion
```

**Expected Result:** The unsuccessful deletion operation is communicated appropriately.

---

### 3.4.23 US-TIM-022 – View Daily Scheduled Activity Summary

**User Story:** As a registered user, I want to view a daily scheduled activity summary so that I can understand the activities planned for a particular day.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-077 – Display a Daily Scheduled Activity Summary

**Scenario:** User views the summary for a selected day.

**Acceptance Criteria:**

```gherkin
Given the user has scheduled activities for a selected day
When the user opens the daily activity summary
Then the system displays the activities scheduled for that day
And displays their available scheduling information
```

**Expected Result:** The daily summary reflects activities scheduled for the selected day.

#### AC-TIM-078 – Display Daily Scheduled Time Information

**Scenario:** User reviews the scheduled time information for a day.

**Acceptance Criteria:**

```gherkin
Given the user has scheduled activities with time information
When the user views the daily summary
Then the system displays the available scheduled time information
And distinguishes scheduled duration from actual recorded time
```

**Expected Result:** Scheduled time information is displayed without being confused with actual time tracking.

#### AC-TIM-079 – Display an Empty Daily Summary

**Scenario:** User selects a day without scheduled activities.

**Acceptance Criteria:**

```gherkin
Given the selected day contains no scheduled activities
When the user opens its daily summary
Then the system displays an appropriate empty state
And does not display activities from other dates
```

**Expected Result:** The daily summary correctly reflects an empty schedule.

---

### 3.4.24 US-TIM-023 – View Total Recorded Time Over Selected Period

**User Story:** As a registered user, I want to view total recorded time over a selected period so that I can understand how much time I actually spent during that period.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-080 – Calculate Total Actual Recorded Time

**Scenario:** User views total recorded time for a selected period.

**Acceptance Criteria:**

```gherkin
Given the user has actual time records within the selected period
When the user requests the total recorded time
Then the system calculates the total using eligible actual time records
And displays the resulting duration
```

**Expected Result:** Total recorded time equals the sum of eligible actual time entries.

#### AC-TIM-081 – Include Timer and Manual Time Records

**Scenario:** User has both timer-based and manually recorded time entries.

**Acceptance Criteria:**

```gherkin
Given the user has timer-based and manual time records
within the selected period
When the user requests total recorded time
Then the system includes eligible records from both sources
And calculates the combined actual duration
```

**Expected Result:** Both supported time-recording methods contribute to the total.

#### AC-TIM-082 – Exclude Records Outside the Selected Period

**Scenario:** User selects a period that excludes some time records.

**Acceptance Criteria:**

```gherkin
Given the user has time records inside and outside the selected period
When the user requests total recorded time
Then the system includes only records within the selected period
And excludes records outside that period
```

**Expected Result:** The total reflects only the selected period.

#### AC-TIM-083 – Exclude Scheduled Duration from Actual Recorded Time

**Scenario:** User has scheduled activities and actual time records.

**Acceptance Criteria:**

```gherkin
Given the user has scheduled activities and actual time records
When the system calculates total recorded time
Then the system uses actual recorded time only
And does not include planned or scheduled duration as actual time
```

**Expected Result:** Scheduled duration is not incorrectly included in actual time totals.

#### AC-TIM-084 – Display Zero Recorded Time When No Records Exist

**Scenario:** User has no eligible time records within the selected period.

**Acceptance Criteria:**

```gherkin
Given the user has no actual time records within the selected period
When the user requests total recorded time
Then the system displays a zero recorded duration
```

**Expected Result:** The total is zero when no eligible time records exist.

---

### 3.4.25 US-TIM-024 – Review Time Records Over Selected Date Range

**User Story:** As a registered user, I want to review time records over a selected date range so that I can examine my recorded time during a specific period.

**Priority:** Must Have

**Release Scope:** MVP

#### AC-TIM-085 – Select a Date Range for Time History

**Scenario:** User selects a valid date range.

**Acceptance Criteria:**

```gherkin
Given the user is viewing time-tracking history
When the user selects a valid start date and end date
Then the system retrieves time records within the selected date range
And displays the relevant records
```

**Expected Result:** Time history reflects the selected date range.

#### AC-TIM-086 – Display Only Records Within the Selected Date Range

**Scenario:** User selects a range that excludes some time records.

**Acceptance Criteria:**

```gherkin
Given the user has time records inside and outside the selected date range
When the user reviews time history
Then the system displays only records within the selected date range
And excludes records outside the range
```

**Expected Result:** Unrelated time records are excluded.

#### AC-TIM-087 – Reject an Invalid Time History Date Range

**Scenario:** User selects an invalid date range.

**Acceptance Criteria:**

```gherkin
Given the user is selecting a date range for time history
When the selected start date is later than the end date
Then the system rejects the invalid date range
And provides appropriate validation feedback
```

**Expected Result:** Invalid date ranges are rejected.

#### AC-TIM-088 – Review Timer and Manual Records Together

**Scenario:** User reviews time history containing both recording methods.

**Acceptance Criteria:**

```gherkin
Given the user has timer-based and manual time records
within the selected date range
When the user reviews time history
Then the system displays the eligible records
And maintains their correct recording source
```

**Expected Result:** Timer-based and manual records remain distinguishable.

#### AC-TIM-089 – Display an Empty State for a Period Without Time Records

**Scenario:** User selects a date range without recorded time.

**Acceptance Criteria:**

```gherkin
Given the selected date range contains no eligible time records
When the user reviews time history
Then the system displays an appropriate empty state
And does not display unrelated records
```

**Expected Result:** An appropriate empty state is displayed.

---

### 3.4.26 Module-Level Business and Validation Rules

The following rules apply to the Time Management module.

#### Scheduled Activity Rules

1. Required activity information must be provided before saving.
2. Scheduled activities must support creation, viewing, editing, and deletion.
3. A scheduled activity must have a valid date and start time.
4. The user must be able to select an activity date from the calendar.
5. The user must be able to specify an end time or duration.
6. Invalid activity time ranges must be rejected.
7. Daily and monthly calendar views must be supported.
8. Calendar information must reflect saved activity dates and times.
9. Upcoming and past classifications must reflect scheduled date and time.
10. Upcoming or past classification does not independently indicate completion status.

#### Reminder Rules

11. Reminders must be associated with valid scheduled activities.
12. Supported predefined reminder options are:
    - At activity start.
    - 5 minutes before.
    - 10 minutes before.
    - 15 minutes before.
    - Custom time.
13. Users must be able to enable, disable, and update reminder settings.
14. Disabled reminders must not be triggered.
15. Deleted activities must not produce active reminders.
16. Reminder delivery failures must not be reported as successful delivery.

#### Timer and Actual Time Rules

17. The timer must support:
    - Start.
    - Pause.
    - Resume.
    - Stop.
18. Paused time must be excluded from actual recorded duration.
19. Previously accumulated active time must be preserved when a timer is paused and resumed.
20. Stopping a timer must finalize its actual active duration.
21. Timer-based records must be maintained in time-tracking history.
22. Actual recorded time must remain separate from scheduled duration.
23. Time tracking must be possible without associating a scheduled activity.

#### Manual Time Recording Rules

24. Manual time entries must contain valid required information.
25. Invalid or incomplete manual time entries must be rejected.
26. Manual time entries must support creation, viewing, editing, and deletion.
27. Manual time entries may be associated with an existing scheduled activity.
28. Manual time tracking must also work without an activity association.

#### Summary and History Rules

29. Timer-based and manual time records must be available in time history.
30. Each recorded session must maintain its relevant date and duration information.
31. Daily scheduled summaries must use scheduled activity information.
32. Actual time summaries must use actual recorded time only.
33. Total recorded time must include eligible timer-based and manual records.
34. Selected date ranges must determine which records are included.
35. Updating or deleting a time record must update affected summaries.
36. Invalid date ranges must be rejected.
37. Empty periods must be handled without producing fabricated records or invalid calculations.

### 3.4.27 Error and Feedback Requirements

| Scenario | Expected Feedback |
|---|---|
| Successful activity creation | Confirmation that the activity was created. |
| Missing activity information | Identification of missing required information. |
| Invalid activity date or time | Identification of the applicable scheduling validation issue. |
| Invalid time range | Notification that the selected time range is invalid. |
| Successful activity update | Confirmation that activity information was updated. |
| Successful activity deletion | Confirmation that the activity was deleted. |
| Cancelled activity deletion | Indication that the activity was not deleted. |
| No scheduled activities | Appropriate empty-state information. |
| Successful reminder configuration | Confirmation that reminder settings were saved. |
| Invalid reminder timing | Identification of the applicable reminder validation issue. |
| Reminder delivery failure | Appropriate notification or handling without falsely reporting successful delivery. |
| Successful timer start | Indication that time tracking has started. |
| Successful timer pause | Indication that time tracking is paused. |
| Successful timer resume | Indication that time tracking has resumed. |
| Successful timer stop | Confirmation that the timer session has ended. |
| Invalid timer operation | Notification that the requested operation is unavailable in the current timer state. |
| Successful timer record | Confirmation that actual time was recorded. |
| Missing manual time information | Identification of missing required information. |
| Invalid manual duration | Notification that the entered duration is invalid. |
| Successful manual entry update | Confirmation that the time entry was updated. |
| Successful manual entry deletion | Confirmation that the entry was deleted. |
| Cancelled manual entry deletion | Indication that the entry was not deleted. |
| No time-tracking history | Appropriate empty-state information. |
| Invalid history date range | Notification that the selected date range is invalid. |
| No records in selected period | Display of zero total recorded time or an appropriate empty state. |
| Failed operation | Appropriate feedback without falsely reporting success. |

Exact user-facing message wording must be finalized during UI and detailed feature design.

### 3.4.28 Section Summary

This section defines detailed acceptance criteria for all 24 Time Management user stories.

The criteria cover scheduled activity management, calendar views, date and time selection, activity classification, reminders, timer operations, actual time recording, activity associations, manual time entries, time history, and selected-period summaries.

**Acceptance Criteria Count:** 89

**User Stories Covered:** 24

**Priority Distribution:**
- Must Have: 24 user stories.
- Should Have: 0 user stories.
- Could Have: 0 user stories.

**Release Scope:**
- MVP: 24 user stories.
- Future: 0 user stories.

All acceptance criteria are identified using the `AC-TIM` prefix and reference their corresponding User Story IDs.