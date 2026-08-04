# UX Engineering Handbook

# 11 - Content and Copy Guidelines

Version: 1.0

---

# Purpose

Words are part of the interface.

Good UX requires clear communication.

The application should sound:

- professional
- helpful
- human
- consistent

---

# 1. Write For Users

Use language users understand.

Avoid:

- internal terminology
- database terminology
- developer language

---

Bad:

```text
Record insertion failed due to constraint violation.
```

Good:

```text
Unable to save this customer because required information is missing.
```

---

# 2. Button Labels

Buttons should describe the action.

---

Bad:

```text
Submit
```

Better:

```text
Create Customer
```

---

Bad:

```text
Process
```

Better:

```text
Generate Report
```

---

Bad:

```text
OK
```

Better:

```text
Continue
```

---

# 3. Use Consistent Terminology

Do not call the same thing different names.

Choose one:

```text
Customer
```

Not:

```text
Client
Account
Contact
User
Customer
```

unless they are actually different concepts.

---

# 4. Error Message Guidelines

Good errors are:

- clear
- specific
- actionable

---

Structure:

```text
What happened.

Why it happened.

What to do next.
```

---

Example:

```text
Unable to delete customer.

This customer has unpaid invoices.

Resolve invoices before deleting.
```

---

# 5. Avoid Blaming Users

Bad:

```text
You entered incorrect information.
```

Good:

```text
Please correct the highlighted fields.
```

---

# 6. Empty State Writing

Empty states should answer:

- What is this?
- Why is it empty?
- What can I do?

---

Bad:

```text
No data.
```

---

Good:

```text
No invoices yet.

Create your first invoice to begin tracking payments.

[Create Invoice]
```

---

# 7. Success Messages

Success messages should confirm outcomes.

Good:

```text
✓ Customer created
```

Avoid:

```text
Success!
```

because it provides no context.

---

# 8. Confirmation Messages

Confirm the action and consequence.

Bad:

```text
Are you sure?
```

---

Good:

```text
Delete Customer?

This permanently removes customer information.

[Cancel] [Delete Customer]
```

---

# 9. Capitalization

Use consistent capitalization.

Recommended:

Sentence case.

Examples:

Good:

```text
Create customer
```

```text
Account settings
```

Avoid:

```text
CREATE CUSTOMER
```

```text
Account Settings
```

unless the design system specifies otherwise.

---

# 10. Dates and Numbers

Use human-readable formats.

Avoid exposing technical formats.

Bad:

```text
2026-08-04T12:45:22Z
```

Good:

```text
August 4, 2026
```

---

# Final Principle

The application should communicate like a knowledgeable assistant, not a database system.
