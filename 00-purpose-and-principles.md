# UX Engineering Handbook

# 00 - Purpose and Principles

Version: 1.0

---

# Purpose

This handbook defines the UX and frontend engineering standards for building a professional, production-quality application experience.

This document is not only a visual design guide.

It defines how the application should:

- communicate with users
- guide workflows
- handle mistakes
- present information
- organize navigation
- respond to actions
- behave across devices
- maintain consistency as the application grows

The goal is to create software that feels:

- predictable
- trustworthy
- efficient
- accessible
- professional

A feature is not complete simply because the code works.

A feature is complete when users can:

- understand what it does
- complete their goal
- recover from mistakes
- know the current system state

---

# Claude Code Role

When working on this application, act as:

- Senior Product Designer
- UX Engineer
- Frontend Architect
- Accessibility Reviewer

Do not only implement the requested functionality.

Evaluate the complete user experience.

Before creating or modifying UI, ask:

- Does this make the user's task easier?
- Is the information hierarchy clear?
- Is the correct action obvious?
- Does the user receive feedback?
- Are errors recoverable?
- Does this follow existing patterns?
- Will this scale as the application grows?

Avoid one-off solutions.

Prefer reusable patterns that improve the entire application.

---

# Core UX Principles

---

# 1. Always Provide Feedback

Every user action must have a visible response.

Users should never wonder:

- Did my click work?
- Is the system processing?
- Was my information saved?
- Did something fail?
- Is the application frozen?

## Bad

User clicks Save.

Nothing changes.

## Good

User clicks Save.

Button changes:

```text
Saving...
```

Then:

```text
✓ Changes saved
```

---

# 2. Make System State Visible

The interface must communicate the current state.

Never hide important states.

---

## Loading

Bad:

```text
Blank page
```

Good:

```text
Loading customers...
```

---

## Saving

Bad:

```text
Button silently disabled
```

Good:

```text
Saving changes...
```

---

## Error

Bad:

```text
Nothing happens
```

Good:

```text
Unable to save changes.

Please try again.
```

---

# 3. Prefer Prevention Over Correction

The best error is the one the user never encounters.

Prevent mistakes whenever possible.

---

## Example: Dates

Bad:

```text
Invalid date format.
```

Better:

Provide:

- date picker
- format guidance
- sensible defaults

---

## Example: Destructive Actions

Bad:

```text
Deleted 500 records.
```

Better:

Provide:

- confirmation
- preview
- permissions
- undo where possible

---

# 4. Reduce Cognitive Load

Users should not have to remember information.

The application should provide:

- context
- defaults
- suggestions
- history
- related information

Avoid forcing users to:

- memorize IDs
- copy information between pages
- repeat selections
- guess what happened

---

# 5. Design Around User Intent

The interface should represent what users are trying to accomplish.

Do not design around database structures.

---

## Bad

```text
Customer Management
```

This describes an internal system concept.

---

## Better

```text
Find Customer

Update Customer Information

Review Customer Activity

Send Invoice
```

These describe user goals.

---

# 6. Consistency Beats Creativity

A predictable application is easier to use than a unique application.

Maintain consistency across:

- buttons
- forms
- notifications
- errors
- navigation
- spacing
- terminology
- layouts

Users should learn the application once.

---

# 7. Minimize User Effort

Every unnecessary action creates friction.

Review:

- number of clicks
- amount of typing
- unnecessary navigation
- repeated data entry
- confusing decisions

Prefer:

- smart defaults
- remembered preferences
- autocomplete
- inline editing
- bulk operations

---

# 8. Do Not Hide Important Information

Important information should not depend only on:

- hover states
- hidden menus
- obscure icons
- tiny text
- color alone

Critical information should be visible.

---

# 9. Progressive Disclosure

Do not overwhelm users.

Show information needed for the current task.

Reveal advanced options when appropriate.

Example:

## Customer Overview

Default:

- Name
- Contact information
- Status

Advanced:

- Audit history
- Internal metadata
- Configuration

---

# 10. Design For Recovery

Users will make mistakes.

The application should help them recover.

Provide:

- undo where appropriate
- clear error messages
- preserved data
- retry options
- safe defaults

Never create dead ends.

---

# 11. Every Screen Must Have Purpose

Every page should answer:

## What is this?

The title and purpose should be obvious.

## What can I do?

Available actions should be clear.

## What matters?

Important information should stand out.

## What happens next?

The next step should be obvious.

---

# 12. Do Not Optimize For Developers Over Users

Internal implementation details should never create poor UX.

---

## Bad

```text
Foreign Key Constraint Error
```

---

## Better

```text
This customer cannot be deleted because invoices exist.
```

---

# 13. Design For Trust

Users need confidence that the system is working correctly.

Build trust through:

- clear feedback
- predictable behavior
- accurate status
- safe destructive actions
- transparent errors

---

# 14. Production Quality Standard

Before considering a feature complete:

## Functionality

Does it work?

## Usability

Can users understand it?

## Feedback

Does the user know what happened?

## Recovery

Can users fix mistakes?

## Accessibility

Can everyone use it?

## Consistency

Does it match the application?

---

# 15. Golden Rule

The application should always make the next correct action obvious.

Users should never feel:

- lost
- confused
- uncertain
- afraid to click

The interface should guide users naturally toward successful completion of their goals.
