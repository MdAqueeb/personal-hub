## 4.9 Dashboard & Overview

The Dashboard & Overview functionality provides registered users with a centralized way to review their personal activities, summaries, and progress across PersonalHub.

It consists of two levels:

1. **Central Dashboard:** Displays combined summaries and relevant information from modules selected by the user.
2. **Individual Module Overviews:** Provides dedicated summaries, activities, and progress information for each application module.

Users can customize which modules appear on their central dashboard without affecting the availability, functionality, or stored information of those modules.

All MVP user stories in this section are classified as Must Have priority.

### 4.9.1 Central Dashboard

#### 4.9.1.1 Access the Central Dashboard

**User Story ID:** US-DSH-001

**Title:** Access the Central Dashboard

**Module:** Dashboard & Overview – Central Dashboard

**Related Functional Requirements:** DSH-FR-001

**User Story:**

As a registered user,  
I want to access a central dashboard after logging in,  
So that I can review relevant information about my personal activities from one place.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="k2t5vx"
Scenario: Successfully access the central dashboard
Given the registered user has successfully logged in
When the user accesses PersonalHub
Then the system shall display the central dashboard
And provide access to relevant dashboard information

Scenario: Prevent unauthenticated dashboard access
Given the user is not authenticated
When the user attempts to access the central dashboard
Then the system shall prevent access to the protected dashboard
And direct the user to the appropriate authentication flow

Scenario: Return to the central dashboard
Given the registered user is accessing another application section
When the user selects the central dashboard navigation option
Then the system shall display the central dashboard
```

**Dependencies:** User & Account Management authentication functionality.

---

#### 4.9.1.2 View Summaries from Selected Modules

**User Story ID:** US-DSH-002

**Title:** View Summaries from Selected Modules

**Module:** Dashboard & Overview – Central Dashboard

**Related Functional Requirements:** DSH-FR-002, DSH-FR-003, DSH-FR-014

**User Story:**

As a registered user,  
I want to view summaries and relevant activities from my selected modules on the central dashboard,  
So that I can understand my personal activities and progress without opening each module separately.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="f4g6kp"
Scenario: Display summaries from selected modules
Given the user has selected multiple modules for the central dashboard
And those modules contain relevant information
When the user opens the central dashboard
Then the system shall display summaries from the selected modules
And include relevant activities and information from those modules

Scenario: Display information from multiple modules together
Given the user has selected multiple modules
And each selected module contains relevant records
When the user opens the central dashboard
Then the system shall display relevant information from the selected modules together

Scenario: Display only selected module information
Given the user has selected specific modules for the central dashboard
When the user opens the central dashboard
Then the system shall display dashboard summaries for the selected modules
And shall not display summaries for modules that are not selected

Scenario: Display relevant information based on available records
Given the user has selected a module for the dashboard
When the module contains available records
Then the system shall display relevant information based on those records
And shall not display unrelated module information
```

**Dependencies:** US-DSH-001, US-DSH-006, relevant module overview functionality.

---

#### 4.9.1.3 Navigate from Dashboard Summaries to Relevant Modules

**User Story ID:** US-DSH-003

**Title:** Navigate from Dashboard Summaries to Relevant Modules

**Module:** Dashboard & Overview – Central Dashboard

**Related Functional Requirements:** DSH-FR-004

**User Story:**

As a registered user,  
I want to navigate from dashboard summaries to their relevant modules or records,  
So that I can access detailed information or perform related actions easily.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="w0gjr8"
Scenario: Navigate from a module summary
Given the user is viewing a summary on the central dashboard
When the user selects the summary
Then the system shall navigate to the relevant module overview

Scenario: Navigate from a specific activity or record
Given the user is viewing an activity or record on the central dashboard
When the user selects that activity or record
Then the system shall navigate to its relevant feature or record details

Scenario: Preserve navigation context
Given the user navigates from the central dashboard to a module
When the user returns to the central dashboard
Then the system shall display the central dashboard
And retain the user's dashboard module selection
```

**Dependencies:** US-DSH-001, US-DSH-002, individual module navigation functionality.

---

#### 4.9.1.4 View Updated Dashboard Information

**User Story ID:** US-DSH-004

**Title:** View Updated Dashboard Information

**Module:** Dashboard & Overview – Central Dashboard

**Related Functional Requirements:** DSH-FR-005, DSH-FR-016

**User Story:**

As a registered user,  
I want the central dashboard to reflect the latest information from my modules,  
So that I can review current activities and progress without relying on outdated summaries.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="5d4kpl"
Scenario: Reflect a newly created module record
Given the user has selected a module for the central dashboard
When the user creates a new record in that module
And returns to the central dashboard
Then the system shall reflect the newly saved information in the relevant dashboard summary

Scenario: Reflect an updated module record
Given the user has an existing record displayed in a dashboard summary
When the user updates that record
And returns to the central dashboard
Then the system shall display the updated information in the relevant summary

Scenario: Reflect a deleted module record
Given the dashboard displays information from an existing module record
When the user deletes that record
And returns to the central dashboard
Then the system shall update the relevant dashboard summary
And shall not continue displaying the deleted record as current information

Scenario: Maintain consistency between module and dashboard information
Given the user has updated information in a module
When the user views the relevant module overview and central dashboard
Then both sections shall reflect the latest saved module information
```

**Dependencies:** US-DSH-001, US-DSH-002, relevant module record management functionality.

---

### 4.9.2 Dashboard Module Selection

#### 4.9.2.1 Display All Modules by Default

**User Story ID:** US-DSH-005

**Title:** Display All Modules by Default

**Module:** Dashboard & Overview – Module Selection

**Related Functional Requirements:** DSH-FR-006

**User Story:**

As a new registered user,  
I want all available core modules to appear on my central dashboard by default,  
So that I can access an overview of PersonalHub's major functionalities without manually configuring the dashboard initially.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="a8w4jt"
Scenario: Display all modules for a new user
Given a new registered user has successfully logged in
And the user has not customized dashboard module selection
When the user opens the central dashboard
Then the system shall display all seven core modules by default

Scenario: Display default modules for a user without saved preferences
Given the registered user does not have saved dashboard module preferences
When the user opens the central dashboard
Then the system shall use the default selection
And display all seven core modules

Scenario: Preserve customized module selection
Given the user has previously customized dashboard module selection
When the user opens the central dashboard again
Then the system shall use the user's saved module selection
And shall not automatically replace it with the default selection
```

**Dependencies:** US-DSH-001, US-DSH-008.

---

#### 4.9.2.2 Select Modules to Display on the Dashboard

**User Story ID:** US-DSH-006

**Title:** Select Modules to Display on the Dashboard

**Module:** Dashboard & Overview – Module Selection

**Related Functional Requirements:** DSH-FR-007

**User Story:**

As a registered user,  
I want to select which application modules appear on my central dashboard,  
So that I can customize the dashboard according to my preferences.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="z2g6ub"
Scenario: View available dashboard modules
Given the user is accessing dashboard module selection
When the module selection interface is opened
Then the system shall display the available core modules

Scenario: Select a module for dashboard display
Given the user is viewing available dashboard modules
When the user selects a module
And saves the selection
Then the system shall include the selected module on the central dashboard

Scenario: Select multiple modules
Given the user is viewing available dashboard modules
When the user selects multiple modules
And saves the selection
Then the system shall display all selected modules on the central dashboard

Scenario: Change existing dashboard module selection
Given the user has an existing dashboard module selection
When the user changes the selected modules
And saves the changes
Then the system shall update the central dashboard according to the new selection
```

**Dependencies:** US-DSH-001, US-DSH-008.

---

#### 4.9.2.3 Add or Remove Modules from the Dashboard

**User Story ID:** US-DSH-007

**Title:** Add or Remove Modules from the Dashboard

**Module:** Dashboard & Overview – Module Selection

**Related Functional Requirements:** DSH-FR-008

**User Story:**

As a registered user,  
I want to add or remove modules from my central dashboard,  
So that I can control which module summaries are displayed without affecting the modules themselves.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="2s6wfk"
Scenario: Add a module to the central dashboard
Given a module is not currently displayed on the user's central dashboard
When the user adds the module to the dashboard
And saves the changes
Then the system shall display the selected module on the central dashboard

Scenario: Remove a module from the central dashboard
Given a module is currently displayed on the user's central dashboard
When the user removes the module
And saves the changes
Then the system shall hide the module summary from the central dashboard

Scenario: Preserve module data after removal
Given the user has removed a module from the central dashboard
When the user accesses the application module
Then the system shall retain the module's existing records and information

Scenario: Preserve module functionality after removal
Given a module is hidden from the central dashboard
When the user navigates to that module through application navigation
Then the system shall allow the user to access its available functionality

Scenario: Re-add a previously removed module
Given the user has previously removed a module from the central dashboard
When the user adds the module again
Then the system shall display its relevant summary
And preserve the module's existing records and information
```

**Dependencies:** US-DSH-006, US-DSH-008, relevant module functionality.

---

#### 4.9.2.4 Maintain Individual Dashboard Module Preferences

**User Story ID:** US-DSH-008

**Title:** Maintain Individual Dashboard Module Preferences

**Module:** Dashboard & Overview – Module Selection

**Related Functional Requirements:** DSH-FR-009

**User Story:**

As a registered user,  
I want my dashboard module selection to be saved separately for my account,  
So that my dashboard preferences remain consistent whenever I access PersonalHub.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="q4x6bn"
Scenario: Save dashboard module preferences
Given the user has selected modules for the central dashboard
When the user saves the selection
Then the system shall store the selected module preferences for that user

Scenario: Restore saved dashboard preferences
Given the user has previously saved dashboard module preferences
When the user logs in again
And opens the central dashboard
Then the system shall display the modules based on the saved preferences

Scenario: Maintain separate preferences for different users
Given multiple registered users have their own PersonalHub accounts
When each user configures dashboard module selection
Then the system shall maintain separate preferences for each user
And shall not apply one user's selection to another user's dashboard

Scenario: Preserve preferences when module records change
Given the user has saved dashboard module preferences
When records in a selected module are created, updated, or deleted
Then the system shall retain the user's dashboard module selection
And update only the relevant module information
```

**Dependencies:** US-DSH-005, US-DSH-006, US-DSH-007.

---

### 4.9.3 Individual Module Overviews

#### 4.9.3.1 Access Individual Module Overviews

**User Story ID:** US-DSH-009

**Title:** Access Individual Module Overviews

**Module:** Dashboard & Overview – Individual Module Overviews

**Related Functional Requirements:** DSH-FR-010, DSH-FR-013

**User Story:**

As a registered user,  
I want to access a dedicated overview for each application module,  
So that I can review detailed information about a particular area of my personal life.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="f6z3mh"
Scenario: Access an individual module overview
Given the registered user is logged in
When the user selects an application module
Then the system shall display the relevant module overview

Scenario: Access a module overview when the module is hidden from the central dashboard
Given the user has removed a module from the central dashboard
When the user accesses that module through application navigation
Then the system shall display its individual module overview

Scenario: Access individual overviews for all core modules
Given the registered user has access to PersonalHub
When the user navigates through the available application modules
Then the system shall provide a dedicated overview for each of the seven core modules

Scenario: Navigate back to the central dashboard
Given the user is viewing an individual module overview
When the user selects the central dashboard navigation option
Then the system shall return the user to the central dashboard
```

**Dependencies:** US-DSH-001, relevant module overview functionality.

---

#### 4.9.3.2 View Activities, Summaries, and Progress in Module Overviews

**User Story ID:** US-DSH-010

**Title:** View Activities, Summaries, and Progress in Module Overviews

**Module:** Dashboard & Overview – Individual Module Overviews

**Related Functional Requirements:** DSH-FR-011, DSH-FR-014, DSH-FR-016

**User Story:**

As a registered user,  
I want to view relevant activities, summaries, and progress information within each module overview,  
So that I can understand the current state of that particular area of my personal life.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="n6w3xa"
Scenario: View a module overview
Given the user has selected an application module
When the user opens its individual overview
Then the system shall display relevant activities, summaries, and progress information for that module

Scenario: Display information based on available records
Given the user has recorded information within a module
When the user opens that module's overview
Then the system shall display relevant information based on the available records

Scenario: Display module progress information
Given the selected module supports progress tracking
When the user opens its overview
Then the system shall display available progress information

Scenario: Reflect updated module information
Given the user has updated a record within a module
When the user opens that module's overview
Then the system shall display the latest saved information

Scenario: Display an appropriate module overview when records are unavailable
Given the user has not created records within a module
When the user opens its overview
Then the system shall display an appropriate empty state
And provide relevant options to begin using the module
```

**Dependencies:** US-DSH-009, relevant module record and progress functionality.

---

#### 4.9.3.3 Navigate from Module Overviews to Relevant Features and Records

**User Story ID:** US-DSH-011

**Title:** Navigate from Module Overviews to Relevant Features and Records

**Module:** Dashboard & Overview – Individual Module Overviews

**Related Functional Requirements:** DSH-FR-012

**User Story:**

As a registered user,  
I want to navigate from a module overview to its relevant features and records,  
So that I can access detailed information and manage my personal records easily.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="3x5n4w"
Scenario: Navigate from a module overview to a feature
Given the user is viewing an individual module overview
When the user selects an available module feature
Then the system shall navigate to the selected feature

Scenario: Navigate from a module overview to a specific record
Given the module overview displays a specific record or activity
When the user selects that record or activity
Then the system shall navigate to its relevant details or management screen

Scenario: Return to the module overview
Given the user has navigated from a module overview to a feature or record
When the user returns to the module overview
Then the system shall display the relevant module overview
```

**Dependencies:** US-DSH-009, US-DSH-010, relevant module navigation functionality.

---

### 4.9.4 Dashboard and Overview States

#### 4.9.4.1 Display Appropriate Empty States and Updated Module Information

**User Story ID:** US-DSH-012

**Title:** Display Appropriate Empty States and Updated Module Information

**Module:** Dashboard & Overview – Dashboard and Overview States

**Related Functional Requirements:** DSH-FR-015, DSH-FR-016

**User Story:**

As a registered user,  
I want the central dashboard and individual module overviews to display appropriate empty states and current information,  
So that I can understand which information is available and identify where I need to add records.

**Priority:** Must Have

**Scope:** MVP

**Acceptance Criteria:**

```gherkin id="6zq7dp"
Scenario: Display an empty state for a selected module without records
Given the user has selected a module for the central dashboard
And the selected module does not contain any records
When the user opens the central dashboard
Then the system shall display an appropriate empty state for that module
And provide a relevant action to begin using the module

Scenario: Display an empty state when no modules are selected
Given the user has removed all modules from the central dashboard
When the user opens the central dashboard
Then the system shall display an appropriate empty dashboard state
And provide an option to select modules for display

Scenario: Reflect newly available module information
Given a module overview or dashboard summary does not contain a particular record
When the user creates and saves that record
And opens the relevant overview
Then the system shall display the newly available information

Scenario: Reflect updated module information
Given a record is displayed in a module overview or dashboard summary
When the user updates that record
Then the system shall reflect the updated information in the relevant overview

Scenario: Reflect removed module information
Given a record is displayed in a module overview or dashboard summary
When the user deletes that record
Then the system shall update the relevant overview
And shall not continue displaying the deleted record as current information
```

**Dependencies:** US-DSH-002, US-DSH-004, US-DSH-010, relevant module functionality.

---

### 4.9.5 Dashboard Customization Scope

The MVP supports module-level dashboard customization.

Users can:

- Select which application modules appear on the central dashboard.
- Add modules to the central dashboard.
- Remove modules from the central dashboard.
- Maintain their own dashboard module selection.

The following advanced customization features are outside the MVP and are classified as Could Have future functionality under DSH-FR-018:

- Selecting individual widgets within a module.
- Rearranging dashboard widgets.
- Creating personalized dashboard layouts.
- Advanced dashboard layout customization.

Removing a module from the central dashboard must never delete its records, disable its features, or remove its individual module overview.

### 4.9.6 Section Summary

| Item | Details |
|---|---|
| Module | Dashboard & Overview |
| Total User Stories | 12 |
| Central Dashboard Stories | 4 |
| Dashboard Module Selection Stories | 4 |
| Individual Module Overview Stories | 3 |
| Dashboard and Overview State Stories | 1 |
| Must Have | 12 |
| Should Have | 0 |
| Could Have | 0 |
| MVP | 12 |
| Future | Advanced dashboard customization |
| Requirement Coverage | DSH-FR-001 to DSH-FR-018 |

All approved MVP Dashboard & Overview functional requirements are covered by the user stories in this section. Advanced customization under DSH-FR-018 is retained as future scope.