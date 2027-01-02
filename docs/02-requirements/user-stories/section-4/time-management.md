
# 4.4 Time Management

## 4.4.1 Overview

The Time Management module allows registered users to schedule activities, manage their daily and monthly calendars, configure reminders, track actual time spent, and review their time usage over selected periods.

The module supports both planned activities and actual time tracking.

- **Scheduled Time:** The date and time when a user plans to perform an activity.
- **Actual Time:** The time a user actually spends performing an activity, recorded through a timer or manual entry.

These two types of time information must be maintained separately to help users compare planned activities with their actual time usage.

### Feature Groups

1. Activity Scheduling
2. Activity Reminders
3. Timer-Based Time Tracking
4. Manual Time Tracking
5. Time Summary & Review

---

## 4.4.2 Activity Scheduling

### US-TIM-001: Create a Scheduled Activity

| Field | Details |
|---|---|
| User Story ID | US-TIM-001 |
| Title | Create a Scheduled Activity |
| Module | Time Management |
| Related Requirements | TIM-FR-001 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Authenticated user |

**User Story**

As a registered user,  
I want to create scheduled activities,  
So that I can plan and organize the activities I intend to perform.

**Acceptance Criteria**

```gherkin id="tim001"
Scenario: Successfully create a scheduled activity
Given the user is authenticated
And the user is on the activity creation interface
When the user enters valid activity information
And saves the activity
Then the system shall create the scheduled activity
And display the saved activity

Scenario: Create an activity with missing required information
Given the user is creating a scheduled activity
When the user submits the activity without required information
Then the system shall prevent activity creation
And display appropriate validation messages

Scenario: Cancel activity creation
Given the user is entering new activity information
When the user cancels without saving
Then the system shall not create the activity
```

### US-TIM-002: View Scheduled Activities

| Field | Details |
|---|---|
| User Story ID | US-TIM-002 |
| Title | View Scheduled Activities |
| Module | Time Management |
| Related Requirements | TIM-FR-002 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-001 |

**User Story**

As a registered user,  
I want to view my scheduled activities,  
So that I can review the activities I have planned.

**Acceptance Criteria**

```gherkin id="tim002"
Scenario: View scheduled activities
Given the user has created scheduled activities
When the user opens the scheduled activities section
Then the system shall display the user's scheduled activities
And show their relevant scheduling information

Scenario: No scheduled activities are available
Given the user has not created any scheduled activities
When the user opens the scheduled activities section
Then the system shall display an appropriate empty state

Scenario: View activities with different scheduled dates
Given the user has activities scheduled on different dates
When the user views scheduled activities
Then the system shall display the activities with their respective dates and times
```

### US-TIM-003: Edit Scheduled Activities

| Field | Details |
|---|---|
| User Story ID | US-TIM-003 |
| Title | Edit Scheduled Activities |
| Module | Time Management |
| Related Requirements | TIM-FR-003 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-001 |

**User Story**

As a registered user,  
I want to edit my scheduled activities,  
So that I can update activity information or change my plans when necessary.

**Acceptance Criteria**

```gherkin id="tim003"
Scenario: Successfully edit a scheduled activity
Given the user has an existing scheduled activity
When the user updates the activity information
And saves the changes
Then the system shall save the updated information
And display the updated activity

Scenario: Submit invalid activity information
Given the user is editing a scheduled activity
When the user submits invalid information
Then the system shall reject the changes
And display appropriate validation messages

Scenario: Cancel activity editing
Given the user has modified an existing scheduled activity
When the user cancels without saving
Then the system shall preserve the previously saved activity information
```

### US-TIM-004: Delete Scheduled Activities

| Field | Details |
|---|---|
| User Story ID | US-TIM-004 |
| Title | Delete Scheduled Activities |
| Module | Time Management |
| Related Requirements | TIM-FR-004 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-001 |

**User Story**

As a registered user,  
I want to delete scheduled activities that I no longer need,  
So that I can keep my schedule organized.

**Acceptance Criteria**

```gherkin id="tim004"
Scenario: Successfully delete a scheduled activity
Given the user has an existing scheduled activity
When the user selects the delete option
And confirms the deletion if confirmation is requested
Then the system shall delete the selected activity
And remove it from the scheduled activities list

Scenario: Cancel activity deletion
Given the user has selected an activity for deletion
When the user cancels the deletion
Then the system shall retain the scheduled activity

Scenario: View schedule after activity deletion
Given a scheduled activity has been successfully deleted
When the user views the schedule
Then the system shall not display the deleted activity as a scheduled activity
```

### US-TIM-005: Assign a Date and Start Time to an Activity

| Field | Details |
|---|---|
| User Story ID | US-TIM-005 |
| Title | Assign a Date and Start Time to an Activity |
| Module | Time Management |
| Related Requirements | TIM-FR-005 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-001 |

**User Story**

As a registered user,  
I want to assign a date and start time to an activity,  
So that I can plan when I intend to perform it.

**Acceptance Criteria**

```gherkin id="tim005"
Scenario: Assign a date and start time
Given the user is creating or editing a scheduled activity
When the user selects a valid date and start time
And saves the activity
Then the system shall save the selected date and start time

Scenario: Update an activity date and start time
Given the user has an existing scheduled activity
When the user changes its date or start time
And saves the changes
Then the system shall update the scheduled date and start time

Scenario: Missing activity date or start time
Given the user is creating an activity
When the user submits the activity without required scheduling information
Then the system shall prevent saving
And display appropriate validation messages
```

### US-TIM-006: Set an Activity End Time or Duration

| Field | Details |
|---|---|
| User Story ID | US-TIM-006 |
| Title | Set an Activity End Time or Duration |
| Module | Time Management |
| Related Requirements | TIM-FR-006 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-005 |

**User Story**

As a registered user,  
I want to set an end time or duration for a scheduled activity,  
So that I can define the planned time required for the activity.

**Acceptance Criteria**

```gherkin id="tim006"
Scenario: Set an activity end time
Given the user has selected an activity date and start time
When the user enters a valid end time
And saves the activity
Then the system shall save the activity with the selected end time

Scenario: Set an activity duration
Given the user has selected an activity date and start time
When the user enters a valid duration
And saves the activity
Then the system shall save the activity with the selected duration

Scenario: End time is earlier than start time
Given the user is configuring an activity time range
When the user selects an end time earlier than the start time for the same scheduled period
Then the system shall reject the invalid time range
And display an appropriate validation message

Scenario: Activity has no configured end time or duration
Given the user is creating an activity
When the user does not provide an end time or duration
And the scheduling information satisfies the applicable requirements
Then the system shall handle the activity according to the supported scheduling configuration
```

### US-TIM-007: View Activities Using Daily and Monthly Calendar Views

| Field | Details |
|---|---|
| User Story ID | US-TIM-007 |
| Title | View Activities Using Daily and Monthly Calendar Views |
| Module | Time Management |
| Related Requirements | TIM-FR-007 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-001 |

**User Story**

As a registered user,  
I want to view my scheduled activities using daily and monthly calendar views,  
So that I can understand my schedule at different time scales.

**Acceptance Criteria**

```gherkin id="tim007"
Scenario: View daily calendar
Given the user has scheduled activities
When the user selects the daily calendar view
Then the system shall display the selected day's scheduled activities

Scenario: View monthly calendar
Given the user has scheduled activities
When the user selects the monthly calendar view
Then the system shall display the monthly calendar
And indicate dates containing scheduled activities

Scenario: Switch between daily and monthly views
Given the user is viewing the calendar
When the user switches between daily and monthly views
Then the system shall display the calendar using the selected view

Scenario: No activities are scheduled in the selected period
Given no activities are scheduled in the selected period
When the user views the calendar
Then the system shall display the calendar without scheduled activities
And provide an appropriate empty state where applicable
```

### US-TIM-008: Select a Calendar Date to View or Schedule Activities

| Field | Details |
|---|---|
| User Story ID | US-TIM-008 |
| Title | Select a Calendar Date to View or Schedule Activities |
| Module | Time Management |
| Related Requirements | TIM-FR-008 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-007, US-TIM-001 |

**User Story**

As a registered user,  
I want to select a date from the calendar,  
So that I can view existing activities or schedule new activities for that date.

**Acceptance Criteria**

```gherkin id="tim008"
Scenario: Select a date to view scheduled activities
Given the user is viewing the calendar
When the user selects a date
Then the system shall display the activities scheduled for that date

Scenario: Select a date with no scheduled activities
Given the user is viewing the calendar
When the user selects a date without scheduled activities
Then the system shall display an appropriate empty state
And allow the user to schedule an activity for that date

Scenario: Select a date to schedule a new activity
Given the user has selected a calendar date
When the user chooses to create a new activity
Then the system shall use the selected date as the activity's scheduled date
And allow the user to configure the activity time
```

### US-TIM-009: Select a Time or Time Range When Scheduling an Activity

| Field | Details |
|---|---|
| User Story ID | US-TIM-009 |
| Title | Select a Time or Time Range When Scheduling an Activity |
| Module | Time Management |
| Related Requirements | TIM-FR-019 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-005, US-TIM-006, US-TIM-008 |

**User Story**

As a registered user,  
I want to select a time or time range when scheduling an activity on a calendar date,  
So that I can define exactly when I intend to perform the activity.

**Acceptance Criteria**

```gherkin id="tim009"
Scenario: Select a start time for a selected calendar date
Given the user has selected a calendar date
And is creating a scheduled activity
When the user selects a valid start time
And saves the activity
Then the system shall associate the selected start time with the selected date

Scenario: Select a time range for a scheduled activity
Given the user has selected a calendar date
And is creating a scheduled activity
When the user selects a valid start and end time
And saves the activity
Then the system shall save the activity with the selected time range

Scenario: Change a previously selected activity time
Given the user has an existing scheduled activity
When the user selects a different start time or time range
And saves the changes
Then the system shall update the activity schedule

Scenario: Select an invalid time range
Given the user is scheduling an activity
When the user selects an invalid time range
Then the system shall reject the time range
And display an appropriate validation message
```

### US-TIM-010: Identify Upcoming and Past Scheduled Activities

| Field | Details |
|---|---|
| User Story ID | US-TIM-010 |
| Title | Identify Upcoming and Past Scheduled Activities |
| Module | Time Management |
| Related Requirements | TIM-FR-020 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-001, US-TIM-005 |

**User Story**

As a registered user,  
I want to identify upcoming and past scheduled activities,  
So that I can understand which activities are still ahead and which scheduled dates have passed.

**Acceptance Criteria**

```gherkin id="tim010"
Scenario: Identify upcoming activities
Given the user has activities scheduled for future dates or times
When the user views the schedule
Then the system shall identify those activities as upcoming

Scenario: Identify past scheduled activities
Given the user has activities scheduled for dates or times that have passed
When the user views the schedule
Then the system shall identify those activities as past scheduled activities

Scenario: View activities around the current time
Given the user has activities scheduled before and after the current date and time
When the user views the schedule
Then the system shall distinguish past and upcoming activities according to their scheduled date and time
```

---

## 4.4.3 Activity Reminders

### US-TIM-011: Configure Reminders for Scheduled Activities

| Field | Details |
|---|---|
| User Story ID | US-TIM-011 |
| Title | Configure Reminders for Scheduled Activities |
| Module | Time Management |
| Related Requirements | TIM-FR-009 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-001, US-TIM-005 |

**User Story**

As a registered user,  
I want to configure reminders for my scheduled activities,  
So that I can receive notifications before or when an activity is due.

**Acceptance Criteria**

```gherkin id="tim011"
Scenario: Enable a reminder for an activity
Given the user is creating or editing a scheduled activity
When the user enables the reminder option
And saves the activity
Then the system shall save the reminder configuration

Scenario: Disable an activity reminder
Given the user has an activity with an enabled reminder
When the user disables the reminder
And saves the changes
Then the system shall update the activity reminder configuration
And shall not trigger the disabled reminder

Scenario: Update an activity reminder
Given the user has an activity with an existing reminder
When the user changes the reminder configuration
And saves the changes
Then the system shall update the reminder configuration
```

### US-TIM-012: Receive Notifications When Activity Reminders Are Due

| Field | Details |
|---|---|
| User Story ID | US-TIM-012 |
| Title | Receive Notifications When Activity Reminders Are Due |
| Module | Time Management |
| Related Requirements | TIM-FR-010 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-011 |

**User Story**

As a registered user,  
I want to receive notifications when my activity reminders become due,  
So that I am reminded about my scheduled activities.

**Acceptance Criteria**

```gherkin id="tim012"
Scenario: Receive a notification when a reminder becomes due
Given the user has a scheduled activity with an enabled reminder
When the configured reminder time is reached
Then the system shall trigger the activity reminder notification

Scenario: Do not notify when a reminder is disabled
Given the user has a scheduled activity with its reminder disabled
When the activity reminder time would otherwise be reached
Then the system shall not trigger the disabled reminder

Scenario: Activity schedule changes after reminder configuration
Given the user has an activity with an enabled reminder
When the user changes the activity's scheduled date or time
Then the system shall update the reminder timing according to the updated schedule
```

### US-TIM-013: Select an Activity Reminder Time

| Field | Details |
|---|---|
| User Story ID | US-TIM-013 |
| Title | Select an Activity Reminder Time |
| Module | Time Management |
| Related Requirements | TIM-FR-021 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-011 |

**User Story**

As a registered user,  
I want to select when I should receive an activity reminder,  
So that I can receive reminders at a time that suits my schedule.

**Acceptance Criteria**

```gherkin id="tim013"
Scenario: Select a reminder at the activity start time
Given the user is configuring an activity reminder
When the user selects the activity start time
And saves the reminder configuration
Then the system shall schedule the reminder at the activity start time

Scenario: Select a predefined reminder interval
Given the user is configuring an activity reminder
When the user selects 5, 10, or 15 minutes before the activity
And saves the reminder configuration
Then the system shall schedule the reminder using the selected interval

Scenario: Select a custom reminder time
Given the user is configuring an activity reminder
When the user selects a valid custom reminder time
And saves the reminder configuration
Then the system shall save the custom reminder timing

Scenario: Change the selected reminder time
Given the user has an existing activity reminder
When the user selects a different reminder timing
And saves the changes
Then the system shall update the reminder schedule
```

---

## 4.4.4 Timer-Based Time Tracking

### US-TIM-014: Start, Pause, Resume, and Stop an Activity Timer

| Field | Details |
|---|---|
| User Story ID | US-TIM-014 |
| Title | Start, Pause, Resume, and Stop an Activity Timer |
| Module | Time Management |
| Related Requirements | TIM-FR-011 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Authenticated user |

**User Story**

As a registered user,  
I want to start, pause, resume, and stop an activity timer,  
So that I can track the time I spend performing activities.

**Acceptance Criteria**

```gherkin id="tim014"
Scenario: Start an activity timer
Given the user is ready to track an activity
And no timer session is currently running
When the user starts the timer
Then the system shall start a new time-tracking session
And begin measuring elapsed time

Scenario: Pause a running timer
Given the user has a running timer
When the user pauses the timer
Then the system shall pause time measurement
And preserve the accumulated elapsed time

Scenario: Resume a paused timer
Given the user has a paused timer
When the user resumes the timer
Then the system shall continue time measurement
From the previously accumulated elapsed time

Scenario: Stop a running timer
Given the user has a running timer
When the user stops the timer
Then the system shall stop time measurement
And finalize the timer session for duration recording

Scenario: Stop a paused timer
Given the user has a paused timer
When the user stops the timer
Then the system shall finalize the session
And preserve the accumulated tracked time

Scenario: Attempt to pause a timer that is not running
Given the timer is not running
When the user attempts to pause it
Then the system shall not change the timer state
And shall handle the invalid action appropriately
```

### US-TIM-015: Record Actual Duration Using the Activity Timer

| Field | Details |
|---|---|
| User Story ID | US-TIM-015 |
| Title | Record Actual Duration Using the Activity Timer |
| Module | Time Management |
| Related Requirements | TIM-FR-012 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-014 |

**User Story**

As a registered user,  
I want the system to record the actual duration of my timer-tracked activities,  
So that I can review how much time I actually spent performing them.

**Acceptance Criteria**

```gherkin id="tim015"
Scenario: Record actual duration after stopping a timer
Given the user has an active timer session
When the user stops the timer
Then the system shall calculate the actual tracked duration
And save the finalized duration

Scenario: Calculate duration when a timer is paused and resumed
Given the user has started a timer
And the user pauses and resumes the timer during the session
When the user stops the timer
Then the system shall record the accumulated running time
And exclude the paused duration

Scenario: View recorded timer duration
Given the user has completed a timer session
When the user views the saved time record
Then the system shall display the recorded actual duration

Scenario: Timer session is interrupted
Given the user has a running timer session
When the application or device is interrupted
Then the system shall handle the session safely
And shall not silently report an inaccurate completed duration
```

### US-TIM-016: Associate Recorded Time With a Relevant Activity

| Field | Details |
|---|---|
| User Story ID | US-TIM-016 |
| Title | Associate Recorded Time With a Relevant Activity |
| Module | Time Management |
| Related Requirements | TIM-FR-013 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-014, US-TIM-015, US-TIM-001 |

**User Story**

As a registered user,  
I want to associate my recorded time with a relevant activity,  
So that I can understand how much time I spend on individual activities.

**Acceptance Criteria**

```gherkin id="tim016"
Scenario: Associate a timer session with an existing activity
Given the user has an existing scheduled activity
When the user starts or associates a timer session with that activity
And finalizes the session
Then the system shall associate the recorded time with the selected activity

Scenario: View time associated with an activity
Given the user has recorded time associated with an activity
When the user views the activity's time records
Then the system shall display the associated recorded time

Scenario: Record time without an existing scheduled activity
Given the user wants to track an activity that has not been scheduled
When the user starts and completes a timer session
Then the system shall allow the time record to be saved without requiring a scheduled activity
```

### US-TIM-017: Maintain Time-Tracking Session History

| Field | Details |
|---|---|
| User Story ID | US-TIM-017 |
| Title | Maintain Time-Tracking Session History |
| Module | Time Management |
| Related Requirements | TIM-FR-014 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-015 |

**User Story**

As a registered user,  
I want the system to maintain my time-tracking session history,  
So that I can preserve and review my previous timer sessions.

**Acceptance Criteria**

```gherkin id="tim017"
Scenario: Maintain a completed timer session
Given the user has completed a timer session
When the system saves the finalized session
Then the system shall maintain the session record
And associate it with its recorded duration and relevant activity when applicable

Scenario: Maintain multiple timer sessions
Given the user has completed multiple timer sessions
When the sessions are saved
Then the system shall maintain each session as an individual record

Scenario: Preserve previous timer session records
Given the user has previously recorded timer sessions
When a new timer session is completed
Then the system shall preserve previous session records
And add the new session to the history
```

### US-TIM-018: View Time-Tracking Session History

| Field | Details |
|---|---|
| User Story ID | US-TIM-018 |
| Title | View Time-Tracking Session History |
| Module | Time Management |
| Related Requirements | TIM-FR-015 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-017 |

**User Story**

As a registered user,  
I want to view my time-tracking session history,  
So that I can review the time I have previously recorded.

**Acceptance Criteria**

```gherkin id="tim018"
Scenario: View timer session history
Given the user has completed timer sessions
When the user opens the time-tracking history
Then the system shall display the available session records
And show their relevant time information

Scenario: View session history with associated activities
Given the user has timer sessions associated with activities
When the user views session history
Then the system shall display the associated activity information where available

Scenario: No timer session history is available
Given the user has not completed any timer sessions
When the user opens the time-tracking history
Then the system shall display an appropriate empty state
```

---

## 4.4.5 Manual Time Tracking

### US-TIM-019: Manually Record Time Spent on an Activity

| Field | Details |
|---|---|
| User Story ID | US-TIM-019 |
| Title | Manually Record Time Spent on an Activity |
| Module | Time Management |
| Related Requirements | TIM-FR-022 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | Authenticated user |

**User Story**

As a registered user,  
I want to manually record the time I spent on an activity without using a timer,  
So that I can maintain accurate time records even when I forget to start a timer.

**Acceptance Criteria**

```gherkin id="tim019"
Scenario: Successfully record time manually
Given the user is on the manual time entry interface
When the user enters valid time information
And saves the entry
Then the system shall create a manual time record
And display the saved entry

Scenario: Associate a manual time entry with an activity
Given the user is manually recording time
When the user selects an existing relevant activity
And saves the entry
Then the system shall associate the time record with the selected activity

Scenario: Record time without an associated scheduled activity
Given the user is manually recording time for an unscheduled activity
When the user enters valid time information
And saves the entry
Then the system shall allow the manual time record to be saved without a scheduled activity

Scenario: Submit invalid manual time information
Given the user is entering a manual time record
When the user submits invalid or incomplete required information
Then the system shall prevent saving
And display appropriate validation messages
```

### US-TIM-020: Edit Manually Recorded Time Entries

| Field | Details |
|---|---|
| User Story ID | US-TIM-020 |
| Title | Edit Manually Recorded Time Entries |
| Module | Time Management |
| Related Requirements | TIM-FR-023 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-019 |

**User Story**

As a registered user,  
I want to edit my manually recorded time entries,  
So that I can correct or update inaccurate time information.

**Acceptance Criteria**

```gherkin id="tim020"
Scenario: Successfully edit a manual time entry
Given the user has an existing manual time entry
When the user updates its time information
And saves the changes
Then the system shall save the updated information
And display the updated entry

Scenario: Submit invalid manual time information
Given the user is editing a manual time entry
When the user submits invalid information
Then the system shall reject the changes
And display appropriate validation messages

Scenario: Cancel manual time entry editing
Given the user has modified a manual time entry
When the user cancels without saving
Then the system shall preserve the previously saved entry
```

### US-TIM-021: Delete Manually Recorded Time Entries

| Field | Details |
|---|---|
| User Story ID | US-TIM-021 |
| Title | Delete Manually Recorded Time Entries |
| Module | Time Management |
| Related Requirements | TIM-FR-023 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-019 |

**User Story**

As a registered user,  
I want to delete manually recorded time entries,  
So that I can remove incorrect or unwanted time records.

**Acceptance Criteria**

```gherkin id="tim021"
Scenario: Successfully delete a manual time entry
Given the user has an existing manual time entry
When the user selects the delete option
And confirms the deletion if confirmation is requested
Then the system shall delete the selected entry
And remove it from the manual time history

Scenario: Cancel manual time entry deletion
Given the user has selected a manual time entry for deletion
When the user cancels the deletion
Then the system shall retain the entry

Scenario: View manual time history after deletion
Given a manual time entry has been deleted
When the user views the manual time history
Then the system shall not display the deleted entry
```

---

## 4.4.6 Time Summary & Review

### US-TIM-022: View a Daily Summary of Scheduled Activities

| Field | Details |
|---|---|
| User Story ID | US-TIM-022 |
| Title | View a Daily Summary of Scheduled Activities |
| Module | Time Management |
| Related Requirements | TIM-FR-016 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-001, US-TIM-002 |

**User Story**

As a registered user,  
I want to view a daily summary of my scheduled activities,  
So that I can understand my planned activities for a particular day.

**Acceptance Criteria**

```gherkin id="tim022"
Scenario: View a daily activity summary
Given the user has scheduled activities for a selected date
When the user views the daily summary
Then the system shall display the scheduled activities for that date
And show their relevant scheduling information

Scenario: View a daily summary with no scheduled activities
Given no activities are scheduled for the selected date
When the user views the daily summary
Then the system shall display an appropriate empty state

Scenario: View a daily summary after schedule changes
Given the user has updated or deleted scheduled activities
When the user views the daily summary
Then the system shall reflect the latest saved activity information
```

### US-TIM-023: View Total Recorded Time Spent Over a Selected Period

| Field | Details |
|---|---|
| User Story ID | US-TIM-023 |
| Title | View Total Recorded Time Spent Over a Selected Period |
| Module | Time Management |
| Related Requirements | TIM-FR-017 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-015, US-TIM-019 |

**User Story**

As a registered user,  
I want to view the total time I have recorded over a selected period,  
So that I can understand how much time I actually spent on my activities.

**Acceptance Criteria**

```gherkin id="tim023"
Scenario: Calculate total recorded time
Given the user has recorded timer-based or manual time entries
And a valid date range is selected
When the user views the total recorded time
Then the system shall calculate the total actual recorded duration
Using applicable records within the selected period
And display the total duration

Scenario: Calculate total time using both recording methods
Given the user has timer-based and manual time records within the selected period
When the user views the total recorded time
Then the system shall include applicable records from both recording methods
And display the combined duration

Scenario: No recorded time exists within the selected period
Given the user has no applicable time records within the selected period
When the user views the total recorded time
Then the system shall display zero recorded time

Scenario: Exclude scheduled duration from actual recorded time
Given the user has scheduled activities with planned durations
And no actual time records exist for those activities
When the user views the total recorded time
Then the system shall not include planned durations in the actual recorded time total
```

### US-TIM-024: Review Time Records Over a Selected Date Range

| Field | Details |
|---|---|
| User Story ID | US-TIM-024 |
| Title | Review Time Records Over a Selected Date Range |
| Module | Time Management |
| Related Requirements | TIM-FR-018 |
| Priority | Must Have |
| Scope | MVP |
| Dependencies | US-TIM-017, US-TIM-019 |

**User Story**

As a registered user,  
I want to review my time records over a selected date range,  
So that I can understand my recorded time usage during a specific period.

**Acceptance Criteria**

```gherkin id="tim024"
Scenario: Review time records for a selected period
Given the user has recorded time entries
When the user selects a valid start date and end date
Then the system shall display applicable time records within the selected period

Scenario: Review timer-based and manual time records
Given the user has timer-based and manual time records
When the user reviews time records for a selected period
Then the system shall display both types of records
And identify their recording methods

Scenario: No time records exist within the selected period
Given the user has no time records within the selected period
When the user reviews the selected period
Then the system shall display an appropriate empty state

Scenario: Select an invalid date range
Given the user is selecting a date range
When the user selects an end date earlier than the start date
Then the system shall reject the invalid date range
And display an appropriate validation message
```

---

## 4.4.7 User Story Summary

| User Story ID | Title | Priority | Scope |
|---|---|---|---|
| US-TIM-001 | Create a Scheduled Activity | Must Have | MVP |
| US-TIM-002 | View Scheduled Activities | Must Have | MVP |
| US-TIM-003 | Edit Scheduled Activities | Must Have | MVP |
| US-TIM-004 | Delete Scheduled Activities | Must Have | MVP |
| US-TIM-005 | Assign a Date and Start Time to an Activity | Must Have | MVP |
| US-TIM-006 | Set an Activity End Time or Duration | Must Have | MVP |
| US-TIM-007 | View Activities Using Daily and Monthly Calendar Views | Must Have | MVP |
| US-TIM-008 | Select a Calendar Date to View or Schedule Activities | Must Have | MVP |
| US-TIM-009 | Select a Time or Time Range When Scheduling an Activity | Must Have | MVP |
| US-TIM-010 | Identify Upcoming and Past Scheduled Activities | Must Have | MVP |
| US-TIM-011 | Configure Reminders for Scheduled Activities | Must Have | MVP |
| US-TIM-012 | Receive Notifications When Activity Reminders Are Due | Must Have | MVP |
| US-TIM-013 | Select an Activity Reminder Time | Must Have | MVP |
| US-TIM-014 | Start, Pause, Resume, and Stop an Activity Timer | Must Have | MVP |
| US-TIM-015 | Record Actual Duration Using the Activity Timer | Must Have | MVP |
| US-TIM-016 | Associate Recorded Time With a Relevant Activity | Must Have | MVP |
| US-TIM-017 | Maintain Time-Tracking Session History | Must Have | MVP |
| US-TIM-018 | View Time-Tracking Session History | Must Have | MVP |
| US-TIM-019 | Manually Record Time Spent on an Activity | Must Have | MVP |
| US-TIM-020 | Edit Manually Recorded Time Entries | Must Have | MVP |
| US-TIM-021 | Delete Manually Recorded Time Entries | Must Have | MVP |
| US-TIM-022 | View a Daily Summary of Scheduled Activities | Must Have | MVP |
| US-TIM-023 | View Total Recorded Time Spent Over a Selected Period | Must Have | MVP |
| US-TIM-024 | Review Time Records Over a Selected Date Range | Must Have | MVP |

**Total User Stories:** 24

**Priority Distribution:**
- Must Have: 24
- Should Have: 0
- Could Have: 0

**Scope Distribution:**
- MVP: 24
- Future: 0

---

## 4.4.8 Module-Level Notes

1. Scheduled activities and actual time records must be maintained separately.
2. Users must be able to create, view, edit, and delete scheduled activities.
3. The calendar must support daily and monthly views.
4. Users must be able to select a calendar date and configure an activity's time or time range for that date.
5. Activity reminders must support the activity start time, 5 minutes, 10 minutes, 15 minutes before, and custom reminder timing.
6. Changes to an activity's scheduled date or time must be reflected in its reminder schedule.
7. Timer-based tracking must support start, pause, resume, and stop operations.
8. Paused duration must not be included in the accumulated actual tracked time.
9. Timer sessions must maintain their own history records.
10. Users must be able to associate timer-based and manually recorded time with relevant activities.
11. Manual time tracking must work even when no scheduled activity exists.
12. Time summaries must use actual recorded time, not planned activity duration.
13. Total recorded time must include applicable timer-based and manual entries within the selected period.
14. Timer interruptions must be handled safely to avoid inaccurate or misleading time records.
15. Deleting a scheduled activity must not unintentionally delete unrelated time records or other linked records.
16. Advanced automatic scheduling, AI-based time optimization, and advanced time analytics are outside the MVP scope.

**End of Section 4.4 – Time Management**
