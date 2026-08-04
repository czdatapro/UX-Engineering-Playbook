# UX Engineering Handbook

# 04 - Feedback, Notifications, and Error Handling

Version: 1.0

---

# Purpose

Users need to understand what is happening inside the application.

Every interaction should communicate:

- what happened
- why it happened
- what the user should do next

A professional application never leaves users guessing.

---

# 1. Feedback Hierarchy

Use the correct feedback pattern for the situation.

Do not use one solution for everything.

Choose based on:

- urgency
- importance
- required action
- persistence
- context

---

# Feedback Types

## Inline Feedback

Use when the message belongs to a specific element.

Examples:

- form validation
- field warnings
- input guidance

Example:

```text
Email Address

[abc]

❌ Enter a valid email address.
```

---

## Toast Notifications

Use for short, temporary, non-blocking messages.

Examples:

- save completed
- copied to clipboard
- background task completed

Example:

```text
✓ Customer saved
```

---

## Banners

Use for important information affecting the current page or application.

Examples:

- system maintenance
- account warning
- missing configuration

Example:

```text
Your subscription expires in 5 days.
Renew now.
```

---

## Dialogs / Modals

Use when the user must make a decision.

Examples:

- delete confirmation
- irreversible action
- important warning

Example:

```text
Delete Customer?

This action cannot be undone.

[Cancel] [Delete]
```

---

# 2. Toast Notification Rules

Toasts are useful but frequently abused.

---

# Use Toasts For

Good examples:

```text
✓ Saved successfully
```

```text
✓ Link copied
```

```text
✓ Export completed
```

---

# Do Not Use Toasts For

Never use toasts for:

- required field errors
- important warnings
- complex explanations
- destructive confirmations
- information the user must act on

Bad:

```text
❌ Something went wrong
```

The message disappears before the user understands it.

---

# Toast Requirements

A toast should:

- be short
- explain the result
- disappear automatically
- not interrupt workflow

Good:

```text
✓ Invoice created
```

Bad:

```text
The invoice creation process has completed successfully and the invoice record has been stored in the database.
```

---

# 3. Native Browser Alerts

Never use:

```javascript
alert()
```

Never use:

```javascript
confirm()
```

Never use:

```javascript
prompt()
```

---

# Why Native Alerts Are Not Allowed

They:

- break application styling
- block the browser
- provide poor UX
- behave differently across devices
- cannot be customized
- create inconsistent experiences

---

# Required Alternative

Use the application's dialog system.

Examples:

- SweetAlert2
- approved design-system dialog component
- accessible modal component

---

# 4. Dialog Rules

Dialogs interrupt the user.

Use them carefully.

---

# Good Uses

Dialogs are appropriate for:

- destructive actions
- important confirmations
- security-sensitive actions
- irreversible changes

---

# Bad Uses

Do not use dialogs for:

- normal information
- simple success messages
- every action confirmation
- replacing inline validation

---

# 5. Destructive Actions

Destructive actions require additional care.

Examples:

- Delete
- Remove
- Cancel subscription
- Permanently erase data

Before destructive actions:

Explain:

1. What will happen.
2. What will be affected.
3. Whether it can be reversed.

Example:

```text
Delete Customer?

This will permanently remove customer data
and cannot be undone.

[Cancel] [Delete Customer]
```

---

# 6. Error Categories

Errors should be classified.

Different errors require different responses.

---

# 6.1 User Errors

The user entered something invalid.

Examples:

- invalid email
- missing required field
- incorrect format

Response:

Explain what to fix.

Example:

```text
Password must contain at least 8 characters.
```

---

# 6.2 Business Logic Errors

The request is valid but cannot happen.

Examples:

- customer already exists
- payment cannot be processed
- record cannot be deleted

Response:

Explain the reason.

Example:

```text
This customer cannot be deleted because invoices exist.
```

---

# 6.3 Server Errors

The system failed unexpectedly.

Examples:

- database failure
- application exception
- service failure

Never show:

```text
SQL Error 5002
NullReferenceException
Database connection failed
```

Users do not need technical details.

Show:

```text
Something went wrong.

Please try again.
```

Log technical details internally.

---

# 6.4 Network Errors

Examples:

- offline connection
- timeout
- unavailable service

Provide:

- clear explanation
- retry option
- preserved work

Example:

```text
Unable to connect.

Check your connection and try again.

[Retry]
```

---

# 7. Error Messages

Good error messages answer:

## What happened?

Example:

```text
Unable to save customer.
```

---

## Why?

Example:

```text
Another customer already uses this email address.
```

---

## What should I do?

Example:

```text
Use a different email address.
```

---

# 8. Never Blame The User

Avoid:

Bad:

```text
You entered invalid data.
```

Better:

```text
Please correct the highlighted fields.
```

---

# 9. Error Recovery

Every error should provide a path forward.

Avoid:

```text
Error occurred.
```

with no action.

Provide:

- retry
- edit
- return
- contact support

---

# 10. Loading States

Loading is feedback.

Never leave users wondering.

---

# Avoid

```text
Blank page
```

---

# Use

```text
Loading customers...
```

or:

```text
Skeleton layout
```

---

# 11. Button States

Buttons must communicate state.

---

Normal:

```text
Save
```

---

Processing:

```text
Saving...
```

---

Disabled:

```text
Save
```

with clear disabled styling.

---

Success:

```text
✓ Saved
```

---

# 12. Global Error Handling

Applications should have centralized handling for:

- unexpected errors
- API failures
- authentication failures
- network failures

Do not handle errors differently on every page.

---

# 13. Error Logging

Users need simple explanations.

Developers need details.

Separate them.

User sees:

```text
Unable to save changes.
Please try again.
```

Developer logs:

```text
Error ID:
Request:
Stack trace:
User:
Timestamp:
```

---

# 14. Success Messages

Not every action needs a message.

Avoid unnecessary noise.

Bad:

Every click:

```text
Success!
```

Good:

Important state changes:

```text
✓ Payment completed
```

---

# 15. Accessibility

Feedback must work for everyone.

Requirements:

- keyboard accessible dialogs
- focus management
- screen reader announcements
- sufficient contrast
- no color-only meaning

---

# Final Principle

Feedback should answer:

"What happened?"

and:

"What should I do next?"

A great application never leaves users uncertain.
