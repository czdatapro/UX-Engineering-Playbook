# UX Engineering Handbook

# 08 - UX Audit Checklist

Version: 1.0

---

# Purpose

This checklist is used before considering a feature complete.

A feature is not finished when:

- the code compiles
- the API works
- the happy path succeeds

A feature is finished when the complete user experience has been reviewed.

Use this checklist during:

- development
- code review
- QA review
- product review
- AI-assisted implementation

---

# 1. Product Understanding Review

Before implementation:

## User Goal

Confirm:

- What is the user trying to accomplish?
- Is the workflow clear?
- Is the primary action obvious?

---

## User Context

Understand:

- Who is using this?
- How often?
- What information do they need?
- What mistakes are likely?

---

## Business Rules

Confirm:

- permissions
- restrictions
- required data
- edge cases

---

# 2. Visual Review

## Layout

Verify:

- Is the page structure consistent?
- Does it follow the application shell?
- Is the hierarchy clear?
- Is important information prioritized?

---

## Spacing

Verify:

- consistent spacing scale
- related information grouped together
- enough breathing room
- no crowded interfaces

---

## Typography

Verify:

- clear headings
- readable text
- proper hierarchy
- no unnecessary oversized elements

---

## Color

Verify:

- semantic color usage
- sufficient contrast
- no color-only meaning
- no excessive colors

---

## Components

Verify:

- existing components reused
- no duplicate patterns
- states handled consistently

---

# 3. Interaction Review

## Buttons

Verify:

- primary action is obvious
- destructive actions are clear
- loading states exist
- disabled states are understandable

---

## Forms

Verify:

- labels exist
- required fields are clear
- validation appears near fields
- errors are understandable
- user input is preserved

---

## Navigation

Verify:

- user knows where they are
- active state is visible
- navigation is predictable

---

# 4. Feedback Review

Every action should answer:

"What happened?"

---

## Success

Verify:

- successful actions provide appropriate feedback
- important changes are confirmed

---

## Loading

Verify:

- no blank screens
- no frozen interactions
- progress is visible

---

## Errors

Verify:

- errors are understandable
- users know what to do next
- technical details are hidden
- recovery exists

---

# 5. Notification Review

Confirm:

## Toasts

Used only for:

- short confirmations
- non-blocking information

Not used for:

- validation
- critical errors
- decisions

---

## Dialogs

Used only for:

- important decisions
- destructive actions
- irreversible changes

---

## Native Browser Alerts

Verify:

Never used:

```javascript
alert()
confirm()
prompt()
```

---

# 6. Data Review

## Tables

Verify:

- useful columns
- sorting where needed
- filtering where needed
- empty states exist
- loading states exist

---

## Search

Verify:

- useful results
- no-result guidance
- filters are visible
- search state is preserved

---

## Data Formatting

Verify:

- dates consistent
- currency consistent
- numbers readable
- terminology consistent

---

# 7. Responsive Review

Test:

## Desktop

Verify:

- layout
- navigation
- data density

---

## Tablet

Verify:

- spacing
- controls
- content priority

---

## Mobile

Verify:

- navigation works
- forms are usable
- buttons are reachable
- tables are adapted
- dialogs fit correctly

---

# 8. Accessibility Review

Verify:

## Keyboard

Can users:

- navigate
- activate controls
- complete workflows?

---

## Focus

Verify:

- visible focus
- correct focus movement
- modal focus handling

---

## Screen Readers

Verify:

- labels exist
- dynamic changes are announced
- errors are associated correctly

---

## Visual

Verify:

- contrast
- text scaling
- color independence

---

# 9. Security UX Review

Verify:

## Permissions

Users understand:

- what they can access
- why something is unavailable

---

## Sensitive Actions

Verify:

- destructive operations require confirmation
- impact is explained

---

## Authentication

Verify:

- expired sessions handled gracefully
- unauthorized states are clear

---

# 10. Performance UX Review

Verify:

- loading states exist
- slow operations communicate progress
- large data sets are handled properly
- users are not blocked unnecessarily

---

# 11. Error Scenario Testing

Test:

## Network Failure

Question:

What happens if the server cannot be reached?

---

## Server Failure

Question:

What happens if the backend fails?

---

## Invalid Input

Question:

Can users recover?

---

## Permission Failure

Question:

Does the user understand why?

---

## Empty Data

Question:

Does the user know what to do next?

---

# 12. AI-Generated UI Smell Test

Review for common AI-generated interface problems.

---

## Too Many Cards

Bad:

Every section becomes:

```text
+----------------+
| Card           |
+----------------+
```

---

## Too Many Colors

Bad:

Every element has a different color.

---

## Too Many Icons

Bad:

Every button has unnecessary decoration.

---

## Generic Labels

Bad:

```text
Manage
Configure
Process
Action
```

Prefer:

```text
Create Invoice
Approve Payment
Update Customer
```

---

## Missing States

Bad:

Only the success state exists.

Missing:

- loading
- empty
- error
- disabled
- permission denied

---

# 13. Final Feature Checklist

Before approval:

## UX

☐ User goal is clear

☐ Primary action is obvious

☐ Workflow is understandable

☐ Errors are recoverable

☐ Feedback exists

---

## Design

☐ Uses design system

☐ Uses approved components

☐ Correct hierarchy

☐ Consistent spacing

☐ Correct typography

---

## Engineering

☐ No duplicate logic

☐ No custom notification systems

☐ No native browser dialogs

☐ Error handling is centralized

☐ Components are reusable

---

## Accessibility

☐ Keyboard works

☐ Labels exist

☐ Focus works

☐ Contrast works

---

## Responsive

☐ Desktop works

☐ Mobile works

☐ Tables adapt

☐ Forms adapt

---

# Final Principle

A professional application is not defined by how much it can do.

It is defined by how easily users can accomplish what they need.
