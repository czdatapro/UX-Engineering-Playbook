# UX Engineering Handbook

# 00 - Core Principles

Version: 2.0

---

# Purpose

This document defines the non-negotiable principles that guide every product decision, design decision, and implementation decision.

These rules apply to:

- developers
- designers
- product managers
- AI coding assistants
- code reviewers

The goal is to create software that is:

- predictable
- understandable
- efficient
- accessible
- maintainable

---

# 1. Build For User Goals, Not Features

A feature is not successful because it exists.

It is successful because the user can accomplish their goal easily.

Before building anything ask:

1. Who is using this?
2. What are they trying to accomplish?
3. What decision are they making?
4. What happens if something goes wrong?

---

# 2. Reduce Cognitive Load

Every screen should help users answer:

1. Where am I?
2. What can I do?
3. What should I do next?

Avoid interfaces that require users to think about the application structure.

The application should make the correct action obvious.

---

# 3. Consistency Beats Creativity

Users learn patterns.

Once a pattern exists:

- reuse it
- maintain it
- improve it globally

Do not create a new experience for every screen.

---

# 4. Stable Interface Principle

The application structure should remain consistent.

Data changes content.

Data does not change the layout.

---

# Good

Customer table with data:

```text
Customers

| Name | Email | Status |
|------|-------|--------|
| John | ...   | Active |
```

---

Customer table without data:

```text
Customers

| Name | Email | Status |
|------|-------|--------|

No customers yet.

[Create Customer]
```

---

# Bad

Removing the entire interface because there is no data.

---

# 5. Information Architecture Rules

The application hierarchy follows:

```
Application

↓

Sidebar Navigation

↓

Feature Area

↓

Page

↓

Tabs

↓

Sections

↓

Fields
```

---

# Navigation Rules

## Sidebar

Used for:

- major business areas
- primary workflows
- product domains

Example:

```text
Customers
Invoices
Reports
Settings
```

---

## Pages

Used for:

- focused tasks
- specific workflows

---

## Tabs

Used for:

- different views of the same object
- closely related information

---

## Sections

Used for:

- grouping related information

---

# Never Use Scrolling As Navigation

Do not create:

```text
Settings

Profile

Security

Billing

Users

Permissions

Integrations

API Keys

Audit Logs

(massive scrolling page)
```

---

# 6. Reuse Before Creating

Before creating anything:

Check:

- existing components
- existing patterns
- existing utilities
- existing workflows

Do not duplicate.

---

# 7. One Design System

The application has:

- one color system
- one typography system
- one spacing system
- one icon system
- one component system

---

# 8. Icon Rules

Never use:

❌ Emoji as icons

❌ Unicode characters

❌ Random symbols

❌ Multiple icon libraries

---

Use:

- one approved icon library
- consistent sizing
- consistent style

---

Icons should support meaning.

Icons should not replace text when meaning is unclear.

---

# 9. Feedback Is Required

Every user action needs appropriate feedback.

Users should know:

- what happened
- whether it succeeded
- what failed
- what to do next

---

# Communication Tools

Use the correct pattern:

## Inline Messages

For:

- field validation
- local problems

---

## Banners

For:

- important ongoing information

---

## Dialogs

For:

- decisions
- destructive actions
- important interruptions

---

## Toasts

Only for:

- completed
- non-blocking
- temporary information

---

# 10. Toast Rule

Toasts are NOT a universal messaging system.

Use:

```text
✓ Customer saved
✓ Export completed
✓ Copied successfully
```

---

Do not use:

```text
Required field missing
```

```text
Permission denied
```

```text
Delete failed
```

These require user attention.

---

# 11. Every Feature Has States

A feature is incomplete without:

## Default

Normal usage.

---

## Loading

The system is working.

---

## Empty

No information exists.

---

## Error

Something failed.

---

## Permission

User cannot perform the action.

---

## Success

The action completed.

---

## Disabled

The action exists but cannot currently be used.

---

# 12. Errors Help Users Recover

Errors should answer:

1. What happened?
2. Why did it happen?
3. What can the user do?

---

Never show:

- stack traces
- database errors
- internal codes
- server details

---

# 13. Accessibility Is Required

Accessibility is not optional.

All interfaces must consider:

- keyboard users
- screen readers
- visual limitations
- motor limitations

---

Requirements:

- semantic HTML
- proper labels
- visible focus
- keyboard support
- accessible names

---

# 14. Mobile Is A First-Class Experience

Mobile is not a smaller desktop.

Consider:

- navigation changes
- touch targets
- content priority
- tables
- forms
- dialogs

---

# 15. Motion Guidelines

Animation exists to communicate.

Use motion for:

- state changes
- relationships
- feedback

Avoid:

- decorative animation
- unnecessary transitions
- slowing users down

---

# 16. Optimistic UI Rules

Use optimistic updates when:

- success is likely
- rollback exists
- the action is reversible

Avoid for:

- payments
- destructive actions
- permission changes
- irreversible actions

---

# 17. Prefer Undo When Appropriate

Use undo instead of confirmation when:

- the action is reversible
- the risk is low

Example:

```text
Customer archived

Undo
```

---

# 18. AI Development Rules

AI assistants must:

- inspect before modifying
- reuse before creating
- follow existing patterns
- consider all states
- question unclear requirements

AI assistants must not:

- invent UI patterns
- add unnecessary dependencies
- create duplicate components
- use browser alerts
- introduce random styling

---

# 19. Final Quality Standard

A feature is not complete because:

- it works
- it compiles
- the happy path succeeds

A feature is complete when:

- users understand it
- errors are handled
- empty states are handled
- permissions are handled
- accessibility is considered
- mobile is considered
- the design system is followed

---

# Final Principle

The best software feels simple because complexity has been handled before the user ever sees it.
