# UX Engineering Handbook

# 10 - Design System Component Catalog

Version: 1.0

---

# Purpose

This document defines the approved reusable UI components.

Components exist to create:

- consistency
- accessibility
- predictable behavior
- faster development

Developers should use these components instead of creating custom alternatives.

---

# 1. Component Rules

Every component must define:

- purpose
- usage
- states
- accessibility requirements
- responsive behavior

---

# 2. Buttons

Buttons represent actions.

They should make the user's intention clear.

---

# 2.1 Primary Button

Use for the main action.

Examples:

- Save
- Create
- Submit
- Continue

Example:

```tsx
<PrimaryButton>
  Save Customer
</PrimaryButton>
```

Rules:

- one primary action per area when possible
- clear action label
- visible loading state

---

# 2.2 Secondary Button

Use for supporting actions.

Examples:

- Cancel
- Back
- Export

---

# 2.3 Danger Button

Use for destructive actions.

Examples:

- Delete
- Remove permanently

Requires:

- confirmation when destructive
- clear wording

---

# 2.4 Icon Buttons

Use only when the meaning is obvious.

Required:

- accessible label
- tooltip when appropriate

Example:

```tsx
<IconButton aria-label="Delete customer">
  <TrashIcon />
</IconButton>
```

---

# 3. Icons

The application must use one approved icon library.

Rules:

Never use:

- emoji
- Unicode characters
- random symbols
- mixed icon libraries

---

# Icons Must:

- support meaning
- have consistent sizing
- follow visual style
- include accessibility labels when needed

---

# 4. Form Components

Use shared form components.

Examples:

```tsx
<FormField>

<Input />

<Select />

<DatePicker />

<Checkbox />

<ValidationMessage />
```

---

# Form Requirements

Every field requires:

- label
- validation behavior
- error state
- accessibility support

---

# 5. Dialog Components

Dialogs are for interruptions requiring attention.

Examples:

- confirmation
- destructive actions
- important decisions

---

Requirements:

- focus management
- keyboard support
- clear actions
- cancel option

---

# 6. Toast Component

Toasts are temporary notifications.

Use for:

- successful completion
- non-blocking updates

Examples:

```text
✓ Customer saved
✓ Export completed
```

---

Do not use for:

- validation
- important errors
- decisions
- required actions

---

# 7. Alert / Banner Components

Use for important contextual information.

Examples:

```text
Your subscription expires soon.
```

---

Use when information must remain visible.

---

# 8. Loading Components

Loading states communicate waiting.

---

# 8.1 Skeleton

Use when the structure is known.

Examples:

- tables
- cards
- dashboards
- profiles
- lists

---

# 8.2 Spinner

Use for short unknown operations.

Examples:

- button action
- small request

---

# 8.3 Progress Indicator

Use for measurable long operations.

Examples:

- upload
- export
- import

---

# 9. Empty State Component

Empty states should guide users.

Required:

- explanation
- next action
- helpful context

Example:

```text
No customers yet.

Create your first customer.

[Create Customer]
```

---

# 10. Data Table Component

Tables should provide:

- sorting
- filtering
- loading
- empty state
- error state
- responsive behavior

---

# 11. Card Component

Cards group related information.

Good uses:

- summaries
- dashboards
- grouped settings

Avoid:

- wrapping everything in cards

---

# 12. Navigation Components

Approved patterns:

- sidebar
- header navigation
- tabs
- breadcrumbs

Each must:

- show current location
- support keyboard navigation
- work responsively

---

# 13. Component State Requirements

Every interactive component should consider:

## Default

Normal state.

---

## Hover

User is interacting.

---

## Focus

Keyboard accessibility.

---

## Disabled

Action unavailable.

---

## Loading

Action processing.

---

## Error

Something failed.

---

## Success

Action completed.

---

# Final Principle

Components are not shortcuts.

They are the encoded decisions that protect product quality.
