---
id: 14 navigation promt patterns
aliases: []
tags: []
---

Allows access to sensitive information **without generating it**, avoiding inaccuracies.
Converts natural-language questions into **system navigation instructions**.

### Example: Healthcare mobile app

When a patient asks, “What is my next appointment?” the AI should:

- avoid generating appointment details
- direct the user to the **Appointment Scheduler** screen
- optionally auto-navigate the app to that location

This prevents hallucinations about medical data, reduces risk, and preserves trust.

### Safety advantages

- Incorrect navigation is a minor inconvenience.
- Incorrect generated medical data can cause harm.
- Users can visually inspect the screen to confirm the information.
- Ensures all displayed content comes from the app's validated data.

### Potential issues

- AI might misroute the user, causing small frustration.
- Systems must avoid showing screens the user should not access.
- The model needs a way to clarify when information **does not exist** in the system.

### Overall assessment

Navigation reframes sensitive tasks into a safer problem. By guiding rather than generating, AI supports users while relying on trusted systems. This approach balances utility, safety, and user autonomy, especially when handling medical, financial, or personal information.

---

## Navigation Patterns

### 1. Direct Navigation Pattern

**Pattern:**
“Tell me where I can find X.”

**Structure:**

```
Identifier for Location, Description of Information in Location
Identifier for Location2, Description of Information in Location2
...
```

**Example:**

```
Tell me where I can find information about my next appointment using the list of information locations below.

-------------------

Login Screen: Allows users to log in or create/reset accounts.

Home Screen: Main screen containing:
    - Profile information
    - Quick access to features (appointments, medication tracker, health tracker)
    - Dashboards with charts
    - Notifications for reminders and upcoming appointments

Appointment Scheduler: Allows scheduling, modifying, or canceling appointments. Includes:
    - Calendar of available dates/times
    - Provider list with openings
    - Appointment details (date, time, location, provider)
```

### 2. Navigate Instead Pattern

**Pattern:**
“Whenever I ask about X, don’t answer. Tell me the location where I can find X.”

**Structure:**

```
Identifier for Location, Description of Information in Location
Identifier for Location2, Description of Information in Location2
...
```

**Example:**

```
Whenever I ask a question about X, don't ever tell me the answer. Instead, tell me the location where I can find X. A description of the different locations where information can be found are below.

-------------------

Login Screen: Allows users to log in or manage account access.

Home Screen: Main screen containing:
    - Profile information
    - Quick access to key features
    - Health dashboards
    - Notifications

Appointment Scheduler: Screen for scheduling or managing appointments. Includes:
    - Calendar
    - Provider availability
    - Appointment confirmation details
```
