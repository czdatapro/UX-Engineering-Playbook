# UX Engineering Handbook

# 12 - Security and Permissions Patterns

Version: 1.0

---

# Purpose

Security is part of the user experience.

A secure application should protect data while still helping users understand:

- what they can do
- what they cannot do
- why something is restricted
- what action they can take next

Security should never feel random or confusing.

---

# 1. Security Principles

## 1.1 Do Not Hide Security Behind Confusion

Users should understand access limitations.

Bad:

A button simply disappears.

User thinks:

"Is the system broken?"

---

Better:

The action is visible but explains:

```text
Edit Customer

You do not have permission to edit this customer.
```

---

# 1.2 Security Must Exist At Every Layer

Frontend restrictions improve UX.

Backend restrictions provide security.

Never rely only on:

- hidden buttons
- disabled controls
- frontend checks

The server must enforce permissions.

---

# 2. Authentication States

The application should clearly handle authentication states.

---

# 2.1 Not Authenticated

User is not signed in.

Example:

```text
Your session has ended.

Please sign in again.

[Sign In]
```

---

# 2.2 Session Expired

Avoid losing user work.

Bad:

```text
401 Unauthorized
```

---

Better:

```text
Your session expired.

Please sign in again to continue.
```

---

# 2.3 Authenticated But Unauthorized

The user is signed in but lacks access.

Example:

```text
You do not have permission to view this report.
```

---

# 3. Permission States

Every feature should consider:

## Can View

User can see information.

---

## Can Create

User can add new information.

---

## Can Edit

User can modify existing information.

---

## Can Delete

User can remove information.

---

## Can Approve

User can perform sensitive actions.

---

# 4. Permission-Based UI

The interface should adapt based on permissions.

---

# Good

A user who cannot delete sees:

```text
Customer Details

[Edit]

Delete

You need administrator permission to delete customers.
```

---

# Bad

The delete button appears.

User clicks.

Nothing happens.

---

# 5. Disabled vs Hidden Actions

Use carefully.

---

# Hide When:

The feature is completely unavailable.

Examples:

- disabled module
- unavailable subscription feature
- user should never access it

---

# Disable When:

The user should understand the action exists.

Examples:

- missing required information
- temporary restriction

---

# Disabled Controls Need Explanation

Bad:

```text
[Delete]
```

(grayed out)

No explanation.

---

Better:

```text
[Delete]

Cannot delete because invoices exist.
```

---

# 6. Sensitive Actions

Sensitive actions require additional protection.

Examples:

- deleting records
- changing permissions
- changing billing
- exporting private information

---

Requirements:

- clear description
- confirmation
- appropriate permission check
- audit trail when needed

---

# 7. Destructive Actions

Destructive actions must be obvious.

Avoid vague wording.

Bad:

```text
Remove
```

---

Better:

```text
Delete Customer Permanently
```

---

Confirmation:

```text
Delete Customer?

This will permanently remove customer information.

This action cannot be undone.

[Cancel] [Delete Customer]
```

---

# 8. Audit Awareness

Important actions should be traceable.

Examples:

- permission changes
- financial changes
- deletions
- approvals

Users may need:

- who performed the action
- when it happened
- what changed

---

# 9. Data Exposure

Never expose information users should not see.

Consider:

- lists
- search results
- exports
- reports
- URLs
- API responses

---

# 10. Error Messages And Security

Do not reveal sensitive information.

Bad:

```text
User john@example.com does not exist.
```

This may reveal account information.

---

Better:

```text
Unable to complete sign in.
Please verify your information.
```

---

# 11. File Upload Security UX

Uploads should communicate:

- allowed formats
- size limits
- progress
- failures

Example:

```text
Upload documents

PDF, JPG, PNG
Maximum size: 10MB
```

---

# 12. Confirmation For Important Changes

Require confirmation for:

- changing account ownership
- changing permissions
- modifying security settings
- removing access

---

# 13. Security UX Checklist

Verify:

☐ Authentication states are clear

☐ Permissions are enforced server-side

☐ Users understand restrictions

☐ Sensitive actions require confirmation

☐ Errors do not expose technical details

☐ User work is preserved when possible

☐ Important actions can be audited

---

# Final Principle

Security should protect users without making them feel lost.

The best security experience is one that is strong, predictable, and understandable.
