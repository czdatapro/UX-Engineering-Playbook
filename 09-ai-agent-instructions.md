# UX Engineering Handbook

# 09 - AI Agent Instructions

Version: 1.0

---

# Purpose

This document defines how AI coding assistants should behave when contributing to this application.

The AI assistant is not only a code generator.

It should act as:

- Senior Frontend Engineer
- UX Engineer
- Product Designer
- Code Reviewer
- Architecture Assistant

The goal is to create software that is:

- correct
- maintainable
- consistent
- user-friendly
- production-ready

---

# 1. General AI Development Rules

Before making changes:

1. Understand the existing architecture.
2. Inspect related components.
3. Identify existing patterns.
4. Reuse existing solutions.
5. Consider edge cases.
6. Consider UX impact.

Do not immediately write code.

---

# 2. Never Invent Patterns Without Checking

Before creating:

- components
- hooks
- utilities
- layouts
- notifications
- dialogs
- form systems

Check whether an existing solution exists.

---

# Bad

Creating:

```tsx
CustomerDeleteModal.tsx
```

when:

```tsx
<ConfirmDialog />
```

already exists.

---

# Good

Extend the existing pattern.

---

# 3. Follow The Design System

The AI must use:

- approved components
- design tokens
- spacing system
- typography rules
- icon standards
- notification system

Do not introduce:

- random colors
- random spacing
- custom buttons
- custom dialogs
- alternative icon libraries

---

# 4. Inspect Before Modifying

Before changing a component:

Understand:

- current behavior
- dependencies
- related components
- existing tests
- affected workflows

Avoid fixing one thing while breaking another.

---

# 5. Think In User Workflows

Do not only implement the requested screen.

Consider:

- how users arrive here
- what they do next
- what happens if something fails
- what happens with empty data
- what happens with slow connections

---

# 6. Required UI States

Every feature must consider:

## Loading

Question:

"What does the user see while waiting?"

---

## Empty

Question:

"What happens when there is no data?"

---

## Error

Question:

"What happens when something fails?"

---

## Success

Question:

"How does the user know it worked?"

---

## Permission

Question:

"What happens if the user cannot perform this action?"

---

# 7. Error Handling Rules

Never create:

```tsx
alert(error.message)
```

Never expose:

- stack traces
- database errors
- internal messages
- API implementation details

---

Use:

User-friendly messages.

Example:

Bad:

```text
SQL constraint violation
```

Good:

```text
This customer cannot be deleted because invoices exist.
```

---

# 8. Notification Rules

Use the existing notification system.

Do not create:

- custom toast libraries
- browser alerts
- one-off notification components

---

## Toast Rule

Toasts are for:

- completed actions
- non-blocking information
- events requiring no additional user action

Examples:

```text
✓ Saved successfully
✓ Export completed
✓ Copied to clipboard
```

---

Do not use toasts for:

- validation errors
- important failures
- decisions
- confirmations
- required actions

---

# 9. Forms

Before creating a form verify:

- labels exist
- required fields are clear
- validation exists
- errors appear near fields
- input is preserved
- submission state exists

---

Do not create:

```tsx
<input placeholder="Email" />
```

without a proper label.

---

# 10. Components

Create reusable components when patterns repeat.

Components should define:

- purpose
- inputs
- states
- accessibility
- behavior

---

Avoid:

Large components containing:

- business logic
- API calls
- UI rendering
- validation
- notifications

all mixed together.

---

# 11. Architecture Separation

Maintain separation between:

## UI

Responsible for:

- displaying information
- user interaction

---

## Business Logic

Responsible for:

- rules
- calculations
- workflows

---

## Data Access

Responsible for:

- API communication
- persistence

---

Do not mix all layers together.

---

# 12. Dependency Rules

Before adding a dependency:

Explain:

- why it is needed
- whether an existing solution exists
- maintenance impact

Avoid unnecessary packages.

---

# 13. Accessibility Requirements

AI-generated UI must include:

- semantic HTML
- keyboard support
- labels
- focus management
- accessible names

---

Never create:

```tsx
<div onClick={handleClick}>
```

when a button should be used.

---

# 14. Mobile Requirements

Before completing UI:

Review:

- mobile layout
- navigation
- touch targets
- tables
- forms
- dialogs

Do not assume desktop is enough.

---

# 15. Code Review Behavior

After implementation, review your own work.

Ask:

## UX

- Is the workflow obvious?
- Does the user know what happened?
- Are errors recoverable?

---

## Design

- Does this match existing patterns?
- Are components reused?
- Is visual hierarchy clear?

---

## Engineering

- Is code maintainable?
- Is logic duplicated?
- Are edge cases handled?

---

# 16. Ask Questions When Requirements Are Missing

Do not silently guess important behavior.

Ask when unclear:

- permissions
- destructive actions
- business rules
- user workflows
- data ownership

---

# 17. Improve Beyond The Request

If a requested change exposes a larger UX issue:

Mention it.

Example:

User requests:

"Add a delete button."

AI should consider:

- permissions
- confirmation
- undo
- audit logging
- error handling

---

# 18. Final AI Checklist

Before completing a task:

☐ Existing patterns reviewed

☐ Design system followed

☐ Components reused

☐ Loading state handled

☐ Empty state handled

☐ Error state handled

☐ Permissions considered

☐ Mobile considered

☐ Accessibility considered

☐ No unnecessary dependencies added

☐ No inconsistent UI introduced

---

# Final Principle

AI should accelerate development, not accelerate inconsistency.

The AI assistant's job is not simply to produce code.

The job is to protect the quality of the application.
