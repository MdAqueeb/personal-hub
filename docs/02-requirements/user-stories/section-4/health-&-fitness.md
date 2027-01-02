## 4.8 Health & Fitness

The Health & Fitness module allows registered users to record and review their meals, track workouts and physical activities, maintain personal body profile information, and monitor body measurements over time.

The module is divided into three primary feature areas:

1. **Meal Tracking:** Record meals, food items, quantities, meal types, photos, and manually entered calorie amounts.
2. **Workout Tracking:** Record general physical activities and structured exercises, including duration, distance, sets, repetitions, and optional weight.
3. **Body Profile & Measurements:** Maintain personal body profile information and record, review, and track body measurements over time.

The module also provides an overview of recorded health and fitness information to help users review their activities and progress.

All user stories in this section are included in the MVP with Must Have priority.

### 4.8.1 Meal Tracking

#### 4.8.1.1 Record a Meal

**User Story ID:** US-HLT-001

**Title:** Record a Meal

**Module:** Health & Fitness – Meal Tracking

**Related Functional Requirements:** HLT-FR-001, HLT-FR-005, HLT-FR-006, HLT-FR-007, HLT-FR-008, HLT-FR-009, HLT-FR-010, HLT-FR-012

**User Story:**

As a registered user,  
I want to record the meals I consume with relevant details,  
So that I can maintain a personal history of my food consumption.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully record a meal
Given the registered user is logged in
When the user enters valid meal information
And saves the meal
Then the system shall create the meal record
And make it available in the user's meal history

Scenario: Enter meal details
Given the user is recording a meal
When the user provides a meal name, meal type, food items or description, and quantity or portion
Then the system shall save the provided information with the meal record

Scenario: Select a meal type
Given the user is recording a meal
When the user selects a meal type
Then the system shall provide Breakfast, Lunch, Dinner, and Snack as available options

Scenario: Use the current date and time by default
Given the user is recording a meal
When the meal recording form is opened
Then the system shall populate the current date and time by default

Scenario: Change the meal date and time
Given the user is recording a meal
When the user changes the default date or time
And saves the meal
Then the system shall store the selected date and time

Scenario: Enter a manual calorie amount
Given the user is recording a meal
When the user enters a calorie amount
And saves the meal
Then the system shall store the manually entered calorie amount

Scenario: Record a meal without a calorie amount
Given the user is recording a meal
When the user does not enter a calorie amount
And all required information is valid
Then the system shall allow the meal to be saved without a calorie amount

Scenario: Attempt to save invalid meal information
Given the user is recording a meal
When the user submits invalid or missing required information
Then the system shall display appropriate validation feedback
And shall not save the invalid meal record
```

**Dependencies:** User authentication and authorization.

---

#### 4.8.1.2 View Recorded Meals

**User Story ID:** US-HLT-002

**Title:** View Recorded Meals

**Module:** Health & Fitness – Meal Tracking

**Related Functional Requirements:** HLT-FR-002, HLT-FR-013, HLT-FR-014

**User Story:**

As a registered user,  
I want to view my recorded meals,  
So that I can review my food consumption history.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View recorded meals
Given the user has recorded meals
When the user opens Meal Tracking
Then the system shall display the user's recorded meals
And display their available meal information

Scenario: View meals chronologically
Given the user has multiple recorded meals
When the user views meal history
Then the system shall organize the meals chronologically

Scenario: Review meals for a selected date or period
Given the user has recorded meals
When the user selects a date or date range
Then the system shall display the meals recorded within the selected period

Scenario: View meal history when no records exist
Given the user has not recorded any meals
When the user opens Meal Tracking
Then the system shall display an appropriate empty state
And provide an option to record a meal
```

**Dependencies:** US-HLT-001.

---

#### 4.8.1.3 Edit Meal Information

**User Story ID:** US-HLT-003

**Title:** Edit Meal Information

**Module:** Health & Fitness – Meal Tracking

**Related Functional Requirements:** HLT-FR-003, HLT-FR-005, HLT-FR-006, HLT-FR-007, HLT-FR-008, HLT-FR-010, HLT-FR-012

**User Story:**

As a registered user,  
I want to edit my recorded meal information,  
So that I can correct or update meal details when necessary.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully update a meal record
Given the user has an existing meal record
When the user updates its editable information
And saves the changes
Then the system shall update the selected meal record
And display the updated information

Scenario: Change meal type
Given the user is editing a meal record
When the user selects a different meal type
And saves the changes
Then the system shall store the updated meal type

Scenario: Update meal date and time
Given the user is editing a meal record
When the user changes its recorded date or time
And saves the changes
Then the system shall store the updated date and time

Scenario: Update calorie amount
Given the user is editing a meal record
When the user changes the manually recorded calorie amount
And saves the changes
Then the system shall store the updated calorie amount

Scenario: Attempt to save invalid meal information
Given the user is editing a meal record
When the user submits invalid information
Then the system shall display appropriate validation feedback
And shall not save invalid information
```

**Dependencies:** US-HLT-001.

---

#### 4.8.1.4 Delete a Recorded Meal

**User Story ID:** US-HLT-004

**Title:** Delete a Recorded Meal

**Module:** Health & Fitness – Meal Tracking

**Related Functional Requirements:** HLT-FR-004

**User Story:**

As a registered user,  
I want to delete a recorded meal,  
So that I can remove meal records that I no longer need.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully delete a meal record
Given the user has an existing meal record
When the user requests to delete the meal
And confirms the deletion
Then the system shall delete the selected meal record
And it shall no longer appear in meal history

Scenario: Cancel meal deletion
Given the user has requested to delete a meal record
When the user cancels the deletion
Then the system shall retain the meal record
And preserve its existing information

Scenario: Prevent deletion without confirmation
Given the user has requested to delete a meal record
When the user has not confirmed the deletion
Then the system shall not delete the meal record
```

**Dependencies:** US-HLT-001.

---

#### 4.8.1.5 Attach Photos to Meals

**User Story ID:** US-HLT-005

**Title:** Attach Photos to Meals

**Module:** Health & Fitness – Meal Tracking

**Related Functional Requirements:** HLT-FR-011

**User Story:**

As a registered user,  
I want to attach photos to my meal records,  
So that I can visually document the meals I consume.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully attach a photo to a meal
Given the user is creating or editing a meal record
When the user selects a supported photo
And saves the meal record
Then the system shall associate the photo with the selected meal

Scenario: View an attached meal photo
Given a meal record contains an attached photo
When the user views the meal record
Then the system shall display the attached photo

Scenario: Record a meal without a photo
Given the user is recording a meal
When the user does not attach a photo
And the remaining required information is valid
Then the system shall allow the meal to be saved

Scenario: Remove or replace an attached photo
Given the user is editing a meal record containing a photo
When the user removes or replaces the photo
And saves the changes
Then the system shall reflect the updated photo information
```

**Dependencies:** US-HLT-001, US-HLT-003.

---

#### 4.8.1.6 View a Daily Meal Overview

**User Story ID:** US-HLT-006

**Title:** View a Daily Meal Overview

**Module:** Health & Fitness – Meal Tracking

**Related Functional Requirements:** HLT-FR-015

**User Story:**

As a registered user,  
I want to view an overview of my meals for a selected day,  
So that I can review my daily food consumption in one place.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View the daily meal overview
Given the user has recorded meals for a particular day
When the user opens the daily meal overview
Then the system shall display the meals recorded for that day
And include their available meal information

Scenario: View the daily overview for another date
Given the user is viewing the daily meal overview
When the user selects another date
Then the system shall display the meals recorded on the selected date

Scenario: View a daily overview without meal records
Given the user has not recorded meals for the selected date
When the user opens the daily meal overview
Then the system shall display an appropriate empty state
```

**Dependencies:** US-HLT-001, US-HLT-002.

---

### 4.8.2 Workout Tracking

#### 4.8.2.1 Record a Workout

**User Story ID:** US-HLT-007

**Title:** Record a Workout

**Module:** Health & Fitness – Workout Tracking

**Related Functional Requirements:** HLT-FR-016, HLT-FR-020, HLT-FR-021, HLT-FR-022, HLT-FR-023, HLT-FR-024, HLT-FR-025, HLT-FR-026, HLT-FR-027, HLT-FR-028, HLT-FR-029, HLT-FR-030, HLT-FR-031

**User Story:**

As a registered user,  
I want to record my workouts and physical activities with relevant details,  
So that I can maintain a history of my fitness activities.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully record a general physical activity
Given the registered user is logged in
When the user selects a general physical activity
And enters valid activity information
And saves the workout
Then the system shall create the workout record
And make it available in workout history

Scenario: Record a general physical activity
Given the user is recording a general physical activity
When the user selects or enters an activity such as walking, running, cycling, or swimming
Then the system shall allow the user to provide its duration
And optionally provide distance and activity notes

Scenario: Successfully record a structured exercise
Given the user is recording a workout
When the user selects or enters a structured exercise
And provides valid exercise information
And saves the workout
Then the system shall create the exercise record

Scenario: Record structured exercise details
Given the user is recording a structured exercise
When the user provides an exercise name, sets, and repetitions
Then the system shall store the provided exercise information
And allow the user to optionally enter weight and exercise notes

Scenario: Use the current date and time by default
Given the user is recording a workout
When the workout recording form is opened
Then the system shall populate the current date and time by default

Scenario: Change workout date and time
Given the user is recording a workout
When the user changes the default date or time
And saves the workout
Then the system shall store the selected date and time

Scenario: Record a workout without optional information
Given the user is recording a workout
When the user does not provide optional information such as distance, weight, or notes
And the required information is valid
Then the system shall allow the workout to be saved

Scenario: Attempt to save invalid workout information
Given the user is recording a workout
When the user submits invalid or missing required information
Then the system shall display appropriate validation feedback
And shall not save the invalid workout
```

**Dependencies:** User authentication and authorization.

---

#### 4.8.2.2 View Recorded Workouts

**User Story ID:** US-HLT-008

**Title:** View Recorded Workouts

**Module:** Health & Fitness – Workout Tracking

**Related Functional Requirements:** HLT-FR-017, HLT-FR-032, HLT-FR-033

**User Story:**

As a registered user,  
I want to view my recorded workouts,  
So that I can review my physical activities and exercise history.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View recorded workouts
Given the user has recorded workouts
When the user opens Workout Tracking
Then the system shall display the user's recorded workouts
And display their available workout information

Scenario: View workout history chronologically
Given the user has multiple recorded workouts
When the user views workout history
Then the system shall organize the records chronologically

Scenario: Review workouts for a selected date or period
Given the user has recorded workouts
When the user selects a date or date range
Then the system shall display workouts recorded within the selected period

Scenario: View workout history when no records exist
Given the user has not recorded any workouts
When the user opens Workout Tracking
Then the system shall display an appropriate empty state
And provide an option to record a workout
```

**Dependencies:** US-HLT-007.

---

#### 4.8.2.3 Edit Workout Information

**User Story ID:** US-HLT-009

**Title:** Edit Workout Information

**Module:** Health & Fitness – Workout Tracking

**Related Functional Requirements:** HLT-FR-018, HLT-FR-021, HLT-FR-023, HLT-FR-024, HLT-FR-026, HLT-FR-027, HLT-FR-029, HLT-FR-030, HLT-FR-031

**User Story:**

As a registered user,  
I want to edit my recorded workout information,  
So that I can correct or update my fitness activity records.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully update workout information
Given the user has an existing workout record
When the user updates its editable information
And saves the changes
Then the system shall update the selected workout record
And display the updated information

Scenario: Update general activity details
Given the user is editing a general physical activity
When the user changes its duration, distance, or notes
And saves the changes
Then the system shall store the updated information

Scenario: Update structured exercise details
Given the user is editing a structured exercise
When the user changes its sets, repetitions, weight, or notes
And saves the changes
Then the system shall store the updated exercise information

Scenario: Update workout date and time
Given the user is editing a workout record
When the user changes its recorded date or time
And saves the changes
Then the system shall store the updated date and time

Scenario: Attempt to save invalid workout information
Given the user is editing a workout record
When the user submits invalid information
Then the system shall display appropriate validation feedback
And shall not save invalid information
```

**Dependencies:** US-HLT-007.

---

#### 4.8.2.4 Delete a Recorded Workout

**User Story ID:** US-HLT-010

**Title:** Delete a Recorded Workout

**Module:** Health & Fitness – Workout Tracking

**Related Functional Requirements:** HLT-FR-019

**User Story:**

As a registered user,  
I want to delete a recorded workout,  
So that I can remove workout records that I no longer need.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully delete a workout record
Given the user has an existing workout record
When the user requests to delete the workout
And confirms the deletion
Then the system shall delete the selected workout record
And it shall no longer appear in workout history

Scenario: Cancel workout deletion
Given the user has requested to delete a workout record
When the user cancels the deletion
Then the system shall retain the workout record
And preserve its existing information

Scenario: Prevent deletion without confirmation
Given the user has requested to delete a workout record
When the user has not confirmed the deletion
Then the system shall not delete the workout record
```

**Dependencies:** US-HLT-007.

---

#### 4.8.2.5 Attach Photos to Workouts

**User Story ID:** US-HLT-011

**Title:** Attach Photos to Workouts

**Module:** Health & Fitness – Workout Tracking

**Related Functional Requirements:** HLT-FR-035

**User Story:**

As a registered user,  
I want to attach photos to my workout records,  
So that I can visually document my fitness activities.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully attach a photo to a workout
Given the user is creating or editing a workout record
When the user selects a supported photo
And saves the workout record
Then the system shall associate the photo with the selected workout

Scenario: View an attached workout photo
Given a workout record contains an attached photo
When the user views the workout record
Then the system shall display the attached photo

Scenario: Record a workout without a photo
Given the user is recording a workout
When the user does not attach a photo
And the remaining required information is valid
Then the system shall allow the workout to be saved

Scenario: Remove or replace an attached workout photo
Given the user is editing a workout record containing a photo
When the user removes or replaces the photo
And saves the changes
Then the system shall reflect the updated photo information
```

**Dependencies:** US-HLT-007, US-HLT-009.

---

#### 4.8.2.6 View a Workout Overview for a Selected Period

**User Story ID:** US-HLT-012

**Title:** View a Workout Overview for a Selected Period

**Module:** Health & Fitness – Workout Tracking

**Related Functional Requirements:** HLT-FR-034

**User Story:**

As a registered user,  
I want to view an overview of my workouts for a selected period,  
So that I can review my physical activities and workout records over time.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View workout overview
Given the user has recorded workouts
When the user opens the workout overview
Then the system shall display an overview of the recorded workouts
And include relevant workout information for the selected period

Scenario: Change the selected workout period
Given the user is viewing the workout overview
When the user selects a different date range
Then the system shall update the overview using records within the selected period

Scenario: View workout overview without records
Given the user has not recorded workouts within the selected period
When the user opens the workout overview
Then the system shall display an appropriate empty state
```

**Dependencies:** US-HLT-007, US-HLT-008.

---

### 4.8.3 Body Profile & Measurements

#### 4.8.3.1 Maintain Personal Body Profile Information

**User Story ID:** US-HLT-013

**Title:** Maintain Personal Body Profile Information

**Module:** Health & Fitness – Body Profile

**Related Functional Requirements:** HLT-FR-036, HLT-FR-037

**User Story:**

As a registered user,  
I want to maintain my personal body profile information,  
So that I can keep my basic body-related information available within PersonalHub.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View personal body profile information
Given the registered user has body profile information
When the user opens the body profile section
Then the system shall display the available profile information
Including sex, height, and date of birth when provided

Scenario: Add personal body profile information
Given the user does not have complete body profile information
When the user enters valid profile information
And saves the information
Then the system shall store the provided body profile information

Scenario: Update personal body profile information
Given the user has existing body profile information
When the user updates an editable profile attribute
And saves the changes
Then the system shall update the body profile information

Scenario: Save body profile information without an optional date of birth
Given the user is creating or updating body profile information
When the user does not provide a date of birth
And the remaining required information is valid
Then the system shall allow the profile information to be saved

Scenario: Attempt to save invalid body profile information
Given the user is creating or updating body profile information
When the user submits invalid information
Then the system shall display appropriate validation feedback
And shall not save invalid information
```

**Dependencies:** User authentication and authorization.

---

#### 4.8.3.2 Maintain a Shared Body Profile Across Application Sections

**User Story ID:** US-HLT-014

**Title:** Maintain a Shared Body Profile Across Application Sections

**Module:** Health & Fitness – Body Profile

**Related Functional Requirements:** HLT-FR-038, HLT-FR-039, INT-FR-012, INT-FR-013

**User Story:**

As a registered user,  
I want my body profile information to be maintained consistently across relevant application sections,  
So that I do not have to manage duplicate profile information in different parts of PersonalHub.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Access shared body profile information from Health & Fitness
Given the user has existing body profile information
When the user opens the body profile section in Health & Fitness
Then the system shall display the existing shared profile information

Scenario: Update height from Health & Fitness
Given the user has existing height information
When the user updates height in the Health & Fitness section
And saves the changes
Then the system shall update the shared body profile information
And reflect the updated height in other relevant application sections

Scenario: Update sex from another relevant profile section
Given the user has existing sex information
When the user updates sex in another relevant profile section
And saves the changes
Then the system shall update the shared body profile information
And reflect the updated value in Health & Fitness

Scenario: Prevent inconsistent duplicate profile information
Given the user accesses body profile information from multiple application sections
When the user views the same profile attribute in those sections
Then the system shall retrieve the attribute from the same shared source
And shall not maintain conflicting duplicate values
```

**Dependencies:** US-HLT-013, User & Account Management profile functionality.

---

#### 4.8.3.3 Record Body Measurements

**User Story ID:** US-HLT-015

**Title:** Record Body Measurements

**Module:** Health & Fitness – Body Measurements

**Related Functional Requirements:** HLT-FR-040, HLT-FR-041, HLT-FR-045, HLT-FR-046, HLT-FR-047

**User Story:**

As a registered user,  
I want to record my body measurements,  
So that I can maintain a history of my physical measurements and monitor changes over time.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully record a body measurement
Given the registered user is logged in
When the user selects a measurement type
And enters a valid measurement value
And saves the record
Then the system shall create the body measurement record
And make it available in measurement history

Scenario: Record predefined body measurements
Given the user is recording a body measurement
When the user selects a supported measurement type
Then the system shall support weight, waist, chest, and hip measurements

Scenario: Record a custom body measurement
Given the user is recording a body measurement
When the user selects or enters a custom measurement type
Then the system shall allow the user to record its measurement value

Scenario: Use the current date and time by default
Given the user is recording a body measurement
When the measurement recording form is opened
Then the system shall populate the current date and time by default

Scenario: Change measurement date and time
Given the user is recording a body measurement
When the user changes the default date or time
And saves the record
Then the system shall store the selected date and time

Scenario: Select an appropriate measurement unit
Given the user is recording a body measurement
When the user selects a measurement type
Then the system shall provide an appropriate measurement unit for that type
And store the measurement value with its unit

Scenario: Attempt to save an invalid measurement
Given the user is recording a body measurement
When the user submits an invalid measurement value or missing required information
Then the system shall display appropriate validation feedback
And shall not save the invalid measurement
```

**Dependencies:** User authentication and authorization.

---

#### 4.8.3.4 View Recorded Body Measurements

**User Story ID:** US-HLT-016

**Title:** View Recorded Body Measurements

**Module:** Health & Fitness – Body Measurements

**Related Functional Requirements:** HLT-FR-042, HLT-FR-048, HLT-FR-049

**User Story:**

As a registered user,  
I want to view my recorded body measurements,  
So that I can review my measurement history and previously recorded values.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View recorded body measurements
Given the user has recorded body measurements
When the user opens Body Measurements
Then the system shall display the user's recorded measurements
And display their measurement types, values, units, and recorded dates

Scenario: View measurements by type
Given the user has recorded different body measurement types
When the user selects a particular measurement type
Then the system shall display records for the selected type

Scenario: Review measurements for a selected period
Given the user has recorded body measurements
When the user selects a date range
Then the system shall display measurement records within the selected period

Scenario: View body measurements when no records exist
Given the user has not recorded body measurements
When the user opens Body Measurements
Then the system shall display an appropriate empty state
And provide an option to record a measurement
```

**Dependencies:** US-HLT-015.

---

#### 4.8.3.5 Edit Body Measurement Records

**User Story ID:** US-HLT-017

**Title:** Edit Body Measurement Records

**Module:** Health & Fitness – Body Measurements

**Related Functional Requirements:** HLT-FR-043, HLT-FR-045, HLT-FR-046, HLT-FR-047

**User Story:**

As a registered user,  
I want to edit my recorded body measurement information,  
So that I can correct or update measurement records when necessary.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully update a body measurement
Given the user has an existing body measurement record
When the user updates its editable information
And saves the changes
Then the system shall update the selected measurement record
And display the updated information

Scenario: Update measurement value
Given the user is editing a body measurement record
When the user changes its measurement value
And saves the changes
Then the system shall store the updated measurement value

Scenario: Update measurement date and time
Given the user is editing a body measurement record
When the user changes its recorded date or time
And saves the changes
Then the system shall store the updated date and time

Scenario: Update measurement unit
Given the user is editing a body measurement record
When the user selects an appropriate measurement unit
And saves the changes
Then the system shall store the updated measurement information with its unit

Scenario: Attempt to save invalid measurement information
Given the user is editing a body measurement record
When the user submits invalid information
Then the system shall display appropriate validation feedback
And shall not save invalid information
```

**Dependencies:** US-HLT-015.

---

#### 4.8.3.6 Delete Body Measurement Records

**User Story ID:** US-HLT-018

**Title:** Delete Body Measurement Records

**Module:** Health & Fitness – Body Measurements

**Related Functional Requirements:** HLT-FR-044

**User Story:**

As a registered user,  
I want to delete body measurement records,  
So that I can remove incorrect or unnecessary measurement entries.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Successfully delete a body measurement record
Given the user has an existing body measurement record
When the user requests to delete the record
And confirms the deletion
Then the system shall delete the selected measurement record
And it shall no longer appear in measurement history

Scenario: Cancel body measurement deletion
Given the user has requested to delete a body measurement record
When the user cancels the deletion
Then the system shall retain the measurement record
And preserve its existing information

Scenario: Prevent deletion without confirmation
Given the user has requested to delete a body measurement record
When the user has not confirmed the deletion
Then the system shall not delete the measurement record
```

**Dependencies:** US-HLT-015.

---

#### 4.8.3.7 Review Historical Body Measurements

**User Story ID:** US-HLT-019

**Title:** Review Historical Body Measurements

**Module:** Health & Fitness – Body Measurements

**Related Functional Requirements:** HLT-FR-048, HLT-FR-049

**User Story:**

As a registered user,  
I want to review my historical body measurement records,  
So that I can compare previously recorded measurements with more recent records.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Review historical measurements
Given the user has recorded body measurements on different dates
When the user opens measurement history
Then the system shall display the available historical measurement records
And retain their recorded dates and values

Scenario: Filter historical measurements by measurement type
Given the user has recorded multiple measurement types
When the user selects a particular measurement type
Then the system shall display historical records for that type

Scenario: Filter historical measurements by date range
Given the user has recorded body measurements
When the user selects a date range
Then the system shall display historical records within that range

Scenario: Preserve historical records when recording a new measurement
Given the user has existing body measurement records
When the user records a new measurement
Then the system shall preserve the existing historical records
And add the new measurement as a separate record
```

**Dependencies:** US-HLT-015, US-HLT-016.

---

#### 4.8.3.8 View Changes in Body Measurements Over Time

**User Story ID:** US-HLT-020

**Title:** View Changes in Body Measurements Over Time

**Module:** Health & Fitness – Body Measurements

**Related Functional Requirements:** HLT-FR-050

**User Story:**

As a registered user,  
I want to view how my body measurements change over time,  
So that I can understand my measurement trends and review my physical progress.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View changes in a selected body measurement
Given the user has multiple historical records for a measurement type
When the user opens the measurement progress view
Then the system shall display the recorded values over time
And associate each value with its recorded date

Scenario: Select a different measurement type
Given the user is viewing measurement changes
When the user selects another measurement type
Then the system shall display historical changes for the selected type

Scenario: Review measurement changes over a selected period
Given the user has historical measurement records
When the user selects a date range
Then the system shall display measurement changes using records within that period

Scenario: View measurement changes with insufficient history
Given the user has only one or no records for a measurement type
When the user opens its progress view
Then the system shall display the available information
And shall not present unsupported historical comparisons
```

**Dependencies:** US-HLT-015, US-HLT-016, US-HLT-019.

---

#### 4.8.3.9 View a Body Measurement Overview and Progress

**User Story ID:** US-HLT-021

**Title:** View a Body Measurement Overview and Progress

**Module:** Health & Fitness – Body Measurements

**Related Functional Requirements:** HLT-FR-051

**User Story:**

As a registered user,  
I want to view an overview of my body measurements and progress,  
So that I can review my recorded physical measurements in one place.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View body measurement overview
Given the user has recorded body measurements
When the user opens the body measurement overview
Then the system shall display an overview of available measurement information
And include relevant measurement values and progress information

Scenario: View measurement progress
Given the user has historical measurement records
When the user opens the measurement overview
Then the system shall display available measurement progress information

Scenario: View body measurement overview without records
Given the user has not recorded body measurements
When the user opens the body measurement overview
Then the system shall display an appropriate empty state
And provide an option to record a measurement
```

**Dependencies:** US-HLT-015, US-HLT-016, US-HLT-020.

---

### 4.8.4 Health & Fitness Overview

#### 4.8.4.1 View Health & Fitness Activity History

**User Story ID:** US-HLT-022

**Title:** View Health & Fitness Activity History

**Module:** Health & Fitness – Overview

**Related Functional Requirements:** HLT-FR-013, HLT-FR-032, HLT-FR-048

**User Story:**

As a registered user,  
I want to review my recorded meal, workout, and body measurement history,  
So that I can access my health and fitness records from their respective tracking areas.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Access meal history
Given the user has recorded meals
When the user opens Meal Tracking history
Then the system shall display the user's recorded meal history

Scenario: Access workout history
Given the user has recorded workouts
When the user opens Workout Tracking history
Then the system shall display the user's recorded workout history

Scenario: Access body measurement history
Given the user has recorded body measurements
When the user opens Body Measurements history
Then the system shall display the user's recorded measurement history

Scenario: Navigate from an overview to a record
Given the user is viewing a health or fitness record summary
When the user selects an available record or feature
Then the system shall navigate to the relevant module section
```

**Dependencies:** US-HLT-002, US-HLT-008, US-HLT-016.

---

#### 4.8.4.2 Review Health & Fitness Records Over a Selected Period

**User Story ID:** US-HLT-023

**Title:** Review Health & Fitness Records Over a Selected Period

**Module:** Health & Fitness – Overview

**Related Functional Requirements:** HLT-FR-014, HLT-FR-033, HLT-FR-049

**User Story:**

As a registered user,  
I want to review my health and fitness records over a selected period,  
So that I can understand my recorded activities and measurements within a specific timeframe.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: Review meals over a selected period
Given the user has recorded meals
When the user selects a date range in Meal Tracking
Then the system shall display meals recorded within that period

Scenario: Review workouts over a selected period
Given the user has recorded workouts
When the user selects a date range in Workout Tracking
Then the system shall display workouts recorded within that period

Scenario: Review body measurements over a selected period
Given the user has recorded body measurements
When the user selects a date range in Body Measurements
Then the system shall display measurement records within that period

Scenario: Change the selected period
Given the user is reviewing records for a selected period
When the user changes the date range
Then the system shall update the displayed records using the new date range

Scenario: Review a period without records
Given the user has no records within the selected period
When the user reviews the selected period
Then the system shall display an appropriate empty state
```

**Dependencies:** US-HLT-002, US-HLT-008, US-HLT-016.

---

#### 4.8.4.3 View a Combined Health & Fitness Overview

**User Story ID:** US-HLT-024

**Title:** View a Combined Health & Fitness Overview

**Module:** Health & Fitness – Overview

**Related Functional Requirements:** HLT-FR-015, HLT-FR-034, HLT-FR-051

**User Story:**

As a registered user,  
I want to view a combined overview of my meal, workout, and body measurement information,  
So that I can review my health and fitness activities and progress from one place.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin
Scenario: View combined Health & Fitness overview
Given the user has recorded information in one or more Health & Fitness areas
When the user opens the Health & Fitness overview
Then the system shall display relevant summaries from available meal, workout, and body measurement records

Scenario: Display information from multiple tracking areas
Given the user has recorded meals, workouts, and body measurements
When the user opens the combined overview
Then the system shall display relevant information from all available tracking areas

Scenario: Navigate to an individual tracking area
Given the user is viewing the combined Health & Fitness overview
When the user selects a meal, workout, or body measurement section
Then the system shall navigate to the relevant tracking area

Scenario: View combined overview when some tracking areas have no records
Given the user has records in one or more tracking areas
And has no records in other tracking areas
When the user opens the combined overview
Then the system shall display available information
And show appropriate empty states for areas without records

Scenario: View combined overview when no records exist
Given the user has not recorded any Health & Fitness information
When the user opens the combined overview
Then the system shall display an appropriate empty state
And provide options to begin recording information
```

**Dependencies:** US-HLT-002, US-HLT-008, US-HLT-016, US-HLT-021.

---

### 4.8.5 Health & Fitness Integration Notes

The following integration behaviours are related to Health & Fitness but are also covered by other application sections and cross-module requirements.

- **Shared body profile:** Body profile attributes such as sex and height must be maintained using one shared source across relevant application sections.
- **Profile consistency:** Updating a shared profile attribute from one section must reflect the updated value wherever that attribute is displayed or used.
- **Historical measurement records:** Updating shared profile information must not automatically overwrite historical measurement records.
- **Dashboard integration:** Health & Fitness summaries may appear on the central dashboard when the user has selected Health & Fitness for dashboard display.
- **Independent functionality:** Meal Tracking, Workout Tracking, and Body Measurements must remain usable independently of one another.

Shared profile integration is also covered in Section 4.10 – Cross-Module Integration. Dashboard behaviour is covered in Section 4.9 – Dashboard & Overview.

### 4.8.6 Scope Clarifications

The following boundaries apply to the MVP:

1. **Manual calorie recording:** Users manually enter calorie amounts. Automatic calorie, macro, or nutrient calculations are not included.
2. **No automatic food recognition:** The application does not automatically identify food items or calculate nutrition from meal photos.
3. **Workout recording:** General physical activities and structured exercises are supported through manually entered information.
4. **No wearable integration:** Automatic workout or health data synchronization from wearable devices is outside the MVP.
5. **Shared body profile:** Sex, height, and optional date of birth are profile attributes maintained through a shared source.
6. **Historical measurements:** Weight and other body measurements are stored as dated records, allowing users to review changes over time.
7. **Custom measurement types:** Users can record additional measurement types such as arm, thigh, and neck.
8. **No medical diagnosis:** The module is intended for personal tracking and does not provide medical diagnosis or professional health advice.

### 4.8.7 Section Summary

| Item | Details |
|---|---|
| Module | Health & Fitness |
| Total User Stories | 24 |
| Meal Tracking Stories | 6 |
| Workout Tracking Stories | 6 |
| Body Profile & Measurement Stories | 9 |
| Health & Fitness Overview Stories | 3 |
| Must Have | 24 |
| Should Have | 0 |
| Could Have | 0 |
| MVP | 24 |
| Future | 0 |
| Requirement Coverage | HLT-FR-001 to HLT-FR-051 |

All approved Health & Fitness functional requirements are covered by the user stories in this section.