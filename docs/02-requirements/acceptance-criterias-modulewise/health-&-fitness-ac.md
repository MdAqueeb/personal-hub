# 3.8 Health & Fitness – Acceptance Criteria

## Overview

This section defines the acceptance criteria for the 24 Health & Fitness user stories.

All stories in this module are classified as **Must Have** and included in the **MVP** release.

The acceptance criteria cover:

- Meal recording and management.
- Meal photo attachments.
- Daily meal overview.
- Workout recording and management.
- Workout photo attachments.
- Workout summaries.
- Personal body profile management.
- Shared body profile information.
- Body measurement recording and management.
- Measurement history and progress.
- Health and Fitness activity history.
- Selected-period and combined overviews.

---

## 3.8.1 Meal Management

### US-HLT-001 – Record Meal

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-001 | Given an authenticated user, when they provide the required meal information and save the record, then the application must create and store the meal under their account. |
| AC-HLT-002 | Given a user is recording a meal, when they select a meal type, then the application must support Breakfast, Lunch, Dinner, and Snack. |
| AC-HLT-003 | Given a user records a meal, when they enter meal details, then the application must store the manually entered calorie information without requiring automatic calorie calculation or food recognition. |
| AC-HLT-004 | Given a meal has been successfully recorded, when the user views the meal, then the application must display the saved information accurately. |

### US-HLT-002 – View Meals

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-005 | Given the user has recorded meals, when they access the meal records, then the application must display meals belonging to their account. |
| AC-HLT-006 | Given multiple meals have been recorded, when the user views the meal records, then each meal must be displayed as a separate record with its relevant details. |
| AC-HLT-007 | Given the user has no recorded meals, when they access the meal records, then the application must display an appropriate empty state. |

### US-HLT-003 – Edit Meal

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-008 | Given an existing meal record, when the user updates its information and saves the changes, then the application must update the selected meal. |
| AC-HLT-009 | Given a meal has been updated, when the user views the record again, then the application must display the updated information rather than the previous values. |
| AC-HLT-010 | Given the user submits invalid or incomplete information, when the application validates the changes, then it must prevent an invalid update and communicate the relevant validation issue. |
| AC-HLT-011 | Given multiple meal records exist, when the user edits one meal, then the application must not unintentionally modify other meal records. |

### US-HLT-004 – Delete Meal

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-012 | Given an existing meal record, when the user requests its deletion, then the application must provide the defined deletion confirmation behavior before completing the operation. |
| AC-HLT-013 | Given the user confirms deletion, when the operation succeeds, then the selected meal must no longer appear among active meal records. |
| AC-HLT-014 | Given the user cancels the deletion operation, when the cancellation is processed, then the meal record must remain unchanged. |
| AC-HLT-015 | Given the user attempts to delete a meal that is unavailable or no longer exists, when the application processes the request, then it must handle the situation without affecting other meal records. |

### US-HLT-005 – Attach Meal Photos

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-016 | Given a user is creating or editing a meal, when they attach a supported photo, then the application must associate the photo with the selected meal record. |
| AC-HLT-017 | Given a meal has an attached photo, when the user views the meal, then the application must display the associated photo. |
| AC-HLT-018 | Given a user attempts to attach an unsupported or invalid file, when the application validates the attachment, then it must reject the attachment and communicate the issue. |
| AC-HLT-019 | Given a photo upload fails, when the application handles the failure, then it must communicate that the attachment was not successfully saved and preserve the meal record. |
| AC-HLT-020 | Given a meal has an attached photo, when the user removes or replaces the photo, then the application must update the attachment associated with that meal without unintentionally changing other meal information. |

### US-HLT-006 – View Daily Meal Overview

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-021 | Given the user has recorded meals, when they open the daily meal overview for a selected date, then the application must display the meals recorded for that date. |
| AC-HLT-022 | Given multiple meal types have been recorded for the selected date, when the daily overview is displayed, then the application must present the records with their corresponding meal types. |
| AC-HLT-023 | Given the user has no meal records for the selected date, when they view the daily overview, then the application must display an appropriate empty state. |
| AC-HLT-024 | Given a meal is created, edited, or deleted, when the user views the corresponding daily overview again, then the overview must reflect the latest saved meal records. |

---

## 3.8.2 Workout Management

### US-HLT-007 – Record Workout

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-025 | Given an authenticated user, when they provide the required workout information and save the record, then the application must create and store the workout under their account. |
| AC-HLT-026 | Given a user records a workout, when they select an activity, then the application must support general activities such as walking, running, cycling, and swimming. |
| AC-HLT-027 | Given a user records a workout, when they select a structured exercise, then the application must support exercises such as bench press, squats, push-ups, and deadlifts. |
| AC-HLT-028 | Given a user records a workout, when they provide applicable workout details, then the application must store the entered information, including duration, distance, sets, repetitions, weight, and notes, as applicable to the record. |
| AC-HLT-029 | Given a workout has been successfully recorded, when the user views the workout, then the application must display the saved information accurately. |

### US-HLT-008 – View Workouts

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-030 | Given the user has recorded workouts, when they access workout records, then the application must display workouts belonging to their account. |
| AC-HLT-031 | Given multiple workouts have been recorded, when the user views the workout records, then each workout must be displayed as a separate record with its relevant details. |
| AC-HLT-032 | Given the user has no recorded workouts, when they access workout records, then the application must display an appropriate empty state. |

### US-HLT-009 – Edit Workout

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-033 | Given an existing workout record, when the user updates its information and saves the changes, then the application must update the selected workout. |
| AC-HLT-034 | Given a workout has been updated, when the user views the record again, then the application must display the updated information. |
| AC-HLT-035 | Given the user submits invalid or incomplete information, when the application validates the changes, then it must prevent an invalid update and communicate the relevant validation issue. |
| AC-HLT-036 | Given multiple workout records exist, when the user edits one workout, then the application must not unintentionally modify other workout records. |

### US-HLT-010 – Delete Workout

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-037 | Given an existing workout record, when the user requests its deletion, then the application must provide the defined deletion confirmation behavior before completing the operation. |
| AC-HLT-038 | Given the user confirms deletion, when the operation succeeds, then the selected workout must no longer appear among active workout records. |
| AC-HLT-039 | Given the user cancels the deletion operation, when the cancellation is processed, then the workout record must remain unchanged. |
| AC-HLT-040 | Given the user attempts to delete a workout that is unavailable or no longer exists, when the application processes the request, then it must handle the situation without affecting other workout records. |

### US-HLT-011 – Attach Workout Photos

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-041 | Given a user is creating or editing a workout, when they attach a supported photo, then the application must associate the photo with the selected workout record. |
| AC-HLT-042 | Given a workout has an attached photo, when the user views the workout, then the application must display the associated photo. |
| AC-HLT-043 | Given a user attempts to attach an unsupported or invalid file, when the application validates the attachment, then it must reject the attachment and communicate the issue. |
| AC-HLT-044 | Given a photo upload fails, when the application handles the failure, then it must communicate that the attachment was not successfully saved and preserve the workout record. |
| AC-HLT-045 | Given a workout has an attached photo, when the user removes or replaces the photo, then the application must update the attachment associated with that workout without unintentionally changing other workout information. |

### US-HLT-012 – View Workout Overview for Selected Period

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-046 | Given the user has recorded workouts, when they select a period for the workout overview, then the application must display workout records belonging to that period. |
| AC-HLT-047 | Given multiple workouts exist within the selected period, when the overview is displayed, then the application must present the relevant workout information and applicable summaries based on the recorded data. |
| AC-HLT-048 | Given no workouts exist within the selected period, when the user views the overview, then the application must display an appropriate empty state. |
| AC-HLT-049 | Given workout records are created, edited, or deleted, when the user views the corresponding period overview again, then the overview must reflect the latest saved records. |

---

## 3.8.3 Personal Body Profile Management

### US-HLT-013 – Maintain Personal Body Profile

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-050 | Given an authenticated user, when they access their personal body profile, then the application must allow them to view the supported profile information. |
| AC-HLT-051 | Given a user creates or updates their body profile, when they provide the supported information, then the application must support sex and height, with date of birth as an optional field. |
| AC-HLT-052 | Given the user submits valid body profile information, when they save the changes, then the application must store the updated profile information under their account. |
| AC-HLT-053 | Given the user submits invalid profile information, when the application validates the input, then it must prevent invalid information from being saved and communicate the relevant validation issue. |
| AC-HLT-054 | Given a body profile has been saved, when the user accesses it again, then the application must display the latest saved information. |

### US-HLT-014 – Maintain Shared Body Profile Across Application Sections

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-055 | Given the user updates shared body profile information, when the changes are successfully saved, then the application must maintain one authoritative source for that profile information. |
| AC-HLT-056 | Given the same body profile information is used in multiple application sections, when the user updates it, then the updated information must be reflected in the relevant sections that use the shared profile. |
| AC-HLT-057 | Given a user accesses the body profile from different application sections, when the profile information is displayed, then the sections must not independently present conflicting saved values. |
| AC-HLT-058 | Given a shared profile update fails, when the application handles the failure, then it must not present unsaved information as successfully updated. |

---

## 3.8.4 Body Measurement Management

### US-HLT-015 – Record Body Measurements

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-059 | Given an authenticated user, when they enter a body measurement and save it, then the application must create a measurement record under their account. |
| AC-HLT-060 | Given a user records a body measurement, when they select a measurement type, then the application must support weight, waist, chest, and hip measurements. |
| AC-HLT-061 | Given a user records a measurement, when they select a custom measurement type, then the application must support custom types such as arm, thigh, and neck. |
| AC-HLT-062 | Given a user records a measurement, when they provide its value, date, and applicable unit, then the application must store the entered information with the measurement record. |
| AC-HLT-063 | Given the user submits an invalid measurement value or incomplete required information, when the application validates the record, then it must prevent the invalid record from being saved and communicate the relevant validation issue. |
| AC-HLT-064 | Given a measurement has been successfully recorded, when the user views it, then the application must display its saved measurement type, value, date, and applicable unit accurately. |

### US-HLT-016 – View Body Measurements

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-065 | Given the user has recorded body measurements, when they access their measurement records, then the application must display measurements belonging to their account. |
| AC-HLT-066 | Given multiple measurement records exist, when the user views them, then the application must distinguish records by measurement type and date. |
| AC-HLT-067 | Given the user has no recorded body measurements, when they access measurement records, then the application must display an appropriate empty state. |
| AC-HLT-068 | Given measurement records use different supported units, when the records are displayed, then the application must identify the applicable unit for each value. |

### US-HLT-017 – Edit Measurement Records

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-069 | Given an existing measurement record, when the user updates its information and saves the changes, then the application must update the selected record. |
| AC-HLT-070 | Given a measurement record has been updated, when the user views it again, then the application must display the latest saved information. |
| AC-HLT-071 | Given the user submits an invalid measurement value or incomplete required information, when the application validates the changes, then it must prevent an invalid update and communicate the relevant validation issue. |
| AC-HLT-072 | Given multiple measurement records exist, when the user edits one record, then the application must not unintentionally modify other measurement records. |

### US-HLT-018 – Delete Measurement Records

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-073 | Given an existing measurement record, when the user requests its deletion, then the application must provide the defined deletion confirmation behavior before completing the operation. |
| AC-HLT-074 | Given the user confirms deletion, when the operation succeeds, then the selected measurement record must no longer appear among active measurement records. |
| AC-HLT-075 | Given the user cancels the deletion operation, when the cancellation is processed, then the measurement record must remain unchanged. |
| AC-HLT-076 | Given the user attempts to delete a measurement record that is unavailable or no longer exists, when the application processes the request, then it must handle the situation without affecting other measurement records. |

### US-HLT-019 – Review Historical Body Measurements

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-077 | Given the user has recorded measurements on different dates, when they access measurement history, then the application must display the available historical records. |
| AC-HLT-078 | Given multiple records exist for a measurement type, when the user reviews its history, then the application must allow the records to be distinguished by their recorded dates and values. |
| AC-HLT-079 | Given the user has no historical records for a selected measurement type, when they review its history, then the application must display an appropriate empty state. |
| AC-HLT-080 | Given a historical measurement record is edited or deleted, when the user reviews the history again, then the displayed records must reflect the latest saved data. |

### US-HLT-020 – View Measurement Changes Over Time

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-081 | Given the user has multiple measurements of the same type recorded on different dates, when they view measurement changes over time, then the application must present the records in a way that allows chronological comparison. |
| AC-HLT-082 | Given measurement records contain different values, when the user reviews their changes over time, then the application must display the recorded values and their corresponding dates accurately. |
| AC-HLT-083 | Given the user has only one measurement record for a selected type, when they access its changes over time, then the application must handle the insufficient historical data without displaying a misleading comparison. |
| AC-HLT-084 | Given no records exist for the selected measurement type, when the user accesses its historical comparison, then the application must display an appropriate empty state. |

### US-HLT-021 – View Body Measurement Overview and Progress

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-085 | Given the user has recorded body measurements, when they access the measurement overview, then the application must display the available measurement information. |
| AC-HLT-086 | Given multiple measurement types have been recorded, when the overview is displayed, then the application must distinguish the measurements by type, value, date, and applicable unit. |
| AC-HLT-087 | Given historical records are available, when the user reviews measurement progress, then the application must present the available changes over time based on the recorded measurements. |
| AC-HLT-088 | Given the user has insufficient measurement records to establish a change over time, when they view the overview, then the application must avoid presenting an unsupported progress comparison. |
| AC-HLT-089 | Given measurement records are created, edited, or deleted, when the user views the overview again, then the displayed measurement information must reflect the latest saved records. |

---

## 3.8.5 Health & Fitness History and Overviews

### US-HLT-022 – View Health & Fitness Activity History

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-090 | Given the user has recorded meals, workouts, or body measurements, when they access Health & Fitness activity history, then the application must display the available records belonging to their account. |
| AC-HLT-091 | Given multiple types of Health & Fitness records exist, when the user reviews activity history, then the application must distinguish meal, workout, and body measurement records. |
| AC-HLT-092 | Given the user has no Health & Fitness records, when they access activity history, then the application must display an appropriate empty state. |
| AC-HLT-093 | Given a Health & Fitness record is created, edited, or deleted, when the user reviews activity history again, then the displayed information must reflect the latest saved records. |

### US-HLT-023 – Review Records Over Selected Period

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-094 | Given the user has Health & Fitness records, when they select a date range, then the application must display the applicable records within that selected period. |
| AC-HLT-095 | Given the selected period contains different types of Health & Fitness records, when the results are displayed, then the application must distinguish the records by their respective types. |
| AC-HLT-096 | Given no Health & Fitness records exist within the selected period, when the user reviews the period, then the application must display an appropriate empty state. |
| AC-HLT-097 | Given the user changes the selected date range, when the application refreshes the results, then it must display records belonging to the newly selected period rather than retaining unrelated results. |
| AC-HLT-098 | Given records within the selected period are created, edited, or deleted, when the user reviews the period again, then the displayed records must reflect the latest saved data. |

### US-HLT-024 – View Combined Health & Fitness Overview

**Priority:** Must Have  
**Release Scope:** MVP

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-099 | Given the user has recorded Health & Fitness information, when they access the combined overview, then the application must present available information from meal, workout, and body measurement records. |
| AC-HLT-100 | Given different types of Health & Fitness records exist, when the combined overview is displayed, then the application must keep each record type distinguishable. |
| AC-HLT-101 | Given the user has records in only some Health & Fitness areas, when they access the combined overview, then the application must display available information and appropriate empty states for areas without records. |
| AC-HLT-102 | Given no Health & Fitness records exist, when the user accesses the combined overview, then the application must display an appropriate overall empty state. |
| AC-HLT-103 | Given a meal, workout, or body measurement record is created, edited, or deleted, when the user accesses the combined overview again, then the overview must reflect the latest saved records. |

---

## 3.8.6 Cross-Cutting Health & Fitness Acceptance Criteria

The following criteria apply across the Health & Fitness module where relevant. They complement the story-specific criteria above and do not replace them.

| AC ID | Acceptance Criteria |
|---|---|
| AC-HLT-104 | Given an authenticated user accesses Health & Fitness information, when the application retrieves or displays records, then it must restrict access to records belonging to that user. |
| AC-HLT-105 | Given a user attempts to access or modify another user's Health & Fitness record without authorization, when the application processes the request, then it must deny the operation and protect the record. |
| AC-HLT-106 | Given a save, update, or delete operation fails, when the application handles the failure, then it must communicate that the operation was unsuccessful and must not present unsaved changes as persisted data. |
| AC-HLT-107 | Given the user navigates between Health & Fitness sections, when they return to previously saved records, then the application must display the latest persisted information. |
| AC-HLT-108 | Given the user records or reviews Health & Fitness information, when the application presents that information, then it must display the stored data accurately without inventing measurements, calories, workout details, or historical values. |

---

## 3.8.7 Module-Level Business Rules and Boundaries

The following rules guide implementation and testing of the Health & Fitness module.

| Area | Approved Rule |
|---|---|
| Meal types | Breakfast, Lunch, Dinner, and Snack are supported. |
| Calorie information | Users manually enter calorie information. Automatic calorie calculation and food recognition are not part of the approved scope. |
| Meal photos | Users can attach photos to meal records. |
| Workout activities | General activities include walking, running, cycling, and swimming. |
| Structured exercises | Examples include bench press, squats, push-ups, and deadlifts. |
| Workout information | Duration, distance, sets, repetitions, weight, and notes are supported as applicable to the workout. |
| Workout photos | Users can attach photos to workout records. |
| Shared body profile | Sex and height are supported; date of birth is optional. |
| Shared profile ownership | HLT-014 owns the shared body profile information. INT-010 covers cross-section propagation and consistency. |
| Standard measurements | Weight, waist, chest, and hip are supported. |
| Custom measurements | Users can record custom types such as arm, thigh, and neck. |
| Measurement history | Measurement records retain their recorded dates and applicable units for historical review. |
| Health integrations | Wearable integrations are not included in the approved MVP scope. |
| Medical functionality | The module records and presents user-provided information; it does not provide medical diagnosis. |

---

## 3.8.8 Items to Confirm During Detailed Design

The following implementation details should be finalized during detailed design rather than assumed in acceptance criteria:

1. **Photo attachment constraints:** Supported file formats, maximum file size, maximum number of photos, and storage limits.
2. **Measurement units:** Supported units for each measurement type and whether users can change units or convert existing records.
3. **Measurement validation:** Acceptable value ranges and precision for each measurement type.
4. **Workout field requirements:** Which fields are required for each general activity or structured exercise.
5. **Overview calculations:** Exact summary metrics and calculation rules for daily meals, workout periods, measurement progress, and the combined overview.
6. **Historical record behavior:** Whether edits to existing records preserve an audit trail or update the existing record only.
7. **Date and time handling:** Time-zone behavior and date-boundary rules for daily and selected-period views.

These decisions must be finalized before creating detailed test cases that depend on them.

---

## 3.8.9 Section Completion Summary

| Item | Count |
|---|---:|
| User stories covered | 24 |
| Story-specific acceptance criteria | 103 |
| Cross-cutting acceptance criteria | 5 |
| **Total acceptance criteria** | **108** |
| Must Have stories | 24 |
| MVP stories | 24 |

**Acceptance Criteria ID Range:** `AC-HLT-001` to `AC-HLT-108`

**Status:** Draft for review

**Traceability:** Every story-specific acceptance criterion is mapped to its corresponding Health & Fitness user story. Cross-cutting criteria apply to the module as a whole.

**Next Section:** 3.9 – Dashboard & Overview.