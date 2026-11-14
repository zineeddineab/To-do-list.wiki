# 🧪 Cahier de Tests & Validation

This page documents the testing procedures, validation checks, and interface states for the To-Do List application.

## 1. Functional Testing Table

| Test ID | Target Feature | Expected Result | Status | Associated US |
| :--- | :--- | :--- | :--- | :--- |
| **TST-01** | Input text field & submit button | User can type a task and trigger creation | Pass | [[Sprint Backlog#US-01\|#US-01]] |
| **TST-02** | Unordered list rendering | Tasks append correctly inside the container | Pass | [[Sprint Backlog#US-02\|#US-02]] |
| **TST-03** | Layout alignment & responsiveness | Interface adapts cleanly to mobile/desktop screens | Pass | [[Sprint Backlog#US-03\|#US-03]] |
| **TST-04** | Toggle completion state (`.completed`) | Clicking task text strikes through the text | Pass | [[Sprint Backlog#US-04\|#US-04]] |
| **TST-05** | Dynamic JavaScript task addition | DOM updates dynamically on form submit | Pass | [[Sprint Backlog#US-05\|#US-05]] |
| **TST-06** | Task deletion mechanism | Delete button removes the specific task node | Pass | [[Sprint Backlog#US-06\|#US-06]] |

## 2. Visual Validation & Notes
* All unit components were tested locally across modern browsers (Chrome, Firefox, Edge).
* Zero console errors reported during dynamic DOM manipulation.