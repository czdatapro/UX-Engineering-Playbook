# UX Engineering Handbook

# 03 - Forms, Validation, and Data Entry

Version: 1.0

---

# Purpose

Forms are where users provide information to the system.

A good form should:

- clearly explain what information is needed
- prevent mistakes
- preserve user work
- provide immediate feedback
- reduce unnecessary effort

A form should never make users guess.

---

# 1. Form Design Principles

Every form should answer:

- What information is required?
- Why is it needed?
- What format should I enter?
- Did my submission succeed?
- What should I fix if something fails?

---

# 2. Labels Are Required

Every input must have a visible label.

Do not rely on placeholders as labels.

Bad:

```text
[ Enter email address ]
```

The label disappears after typing.

---

Good:

```text
Email Address

[________________]
```

---

# 2.1 Placeholder Rules

Placeholders may provide examples.

They should not replace labels.

Good:

```text
Phone Number

[____________]

Example: (555) 123-4567
```

Bad:

```text
[555-123-4567]
```

---

# 3. Required Fields

Required fields must be clear before submission.

Use:

```text
Email Address *
```

or:

```text
Email Address

Required
```

---

Do not force users to submit before discovering required information.

---

# 4. Field Grouping

Group related information.

Good:

```text
Personal Information

First Name
Last Name
Email


Address

Street
City
State
Zip
```

---

Bad:

A long list of unrelated fields.

---

# 5. Error Placement

Errors belong near the problem.

Never show only:

```text
There were validation errors.
```

at the top of the page.

---

Good:

```text
Email Address

[invalid@email]

❌ Please enter a valid email address.
```

---

# 5.1 Error Behavior

When validation fails:

The application should:

1. Highlight invalid fields.
2. Show errors next to fields.
3. Focus the first invalid field.
4. Scroll to the error if needed.
5. Preserve entered information.

---

# 6. Validation Timing

Validation should help users.

Do not annoy users.

---

## Validate Immediately

Good for:

- username availability
- password requirements
- formatting
- duplicate values

---

## Validate On Blur

Good for:

- email
- phone
- dates
- required fields

---

## Validate On Submit

Good for:

- complex forms
- server-side rules

---

Avoid showing errors before the user interacts with a field.

Bad:

User opens form.

Immediately:

```text
❌ Name required
❌ Email required
❌ Phone required
```

---

# 7. Preserve User Input

Never erase user-entered data because of an error.

Bad:

User fills out form.

Submission fails.

Everything disappears.

---

Good:

Data remains.

User fixes the problem.

---

# 8. Server Validation

Client validation improves experience.

Server validation protects data.

Always validate on the server.

Never trust:

- browser validation
- client state
- hidden fields
- user input

---

# 9. Data Entry Efficiency

Reduce unnecessary typing.

Use:

- defaults
- autocomplete
- remembered values
- recently used options
- smart suggestions

---

# 10. Input Formatting

Help users enter correct data.

Examples:

Phone:

```text
(555) 123-4567
```

Currency:

```text
$1,250.00
```

Dates:

Use consistent formats.

---

# 11. Select Fields

Avoid large dropdowns when possible.

Bad:

```text
Country

[Select one ▼]

200 options
```

Better:

- searchable dropdown
- autocomplete
- grouped options

---

# 12. Multi-Step Forms

Use multiple steps when:

- the form is long
- sections are unrelated
- completion requires decisions

Each step should:

- have a clear purpose
- show progress
- allow going back
- preserve data

---

# 13. Submission Behavior

When submitting:

Disable duplicate submissions.

Example:

Before:

```text
[Save]
```

During:

```text
[Saving...]
```

After:

```text
✓ Saved
```

---

# 14. Unsaved Changes

Warn users when leaving a page with unsaved work.

Especially for:

- long forms
- configuration pages
- important records

---

# 15. Accessibility

Forms must support:

- keyboard navigation
- screen readers
- proper labels
- error announcements
- focus management

Required:

```html
<label>
```

or equivalent accessible labeling.

---

# 16. Form Components

Use shared components.

Examples:

```tsx
<FormField />

<Input />

<Select />

<DatePicker />

<ValidationMessage />
```

Do not recreate form behavior repeatedly.

---

# Final Principle

A good form feels obvious.

The user should never ask:

"What does this field mean?"

"Did it save?"

"What went wrong?"

The form should guide them from start to completion.
