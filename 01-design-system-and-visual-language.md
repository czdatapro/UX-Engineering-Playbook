# UX Engineering Handbook

# 01 - Design System and Visual Language

Version: 1.0

---

# Purpose

The design system defines the visual language and reusable patterns of the application.

The purpose is not simply to make the application look consistent.

The purpose is to make the application:

- easier to understand
- faster to use
- easier to maintain
- predictable across features
- accessible to all users

A design system is a collection of decisions.

It prevents every developer from creating their own interpretation of the interface.

---

# 1. Design System Principles

## 1.1 Components Must Encode Decisions

The design system should make the correct choice easy.

Prefer:

```tsx
<PrimaryButton>
  Save Customer
</PrimaryButton>
```

over:

```tsx
<button className="bg-blue-500 text-white px-4 py-2">
  Save Customer
</button>
```

The component should define:

- appearance
- behavior
- accessibility
- states
- interaction rules

---

# 1.2 Avoid Random Styling

Do not create UI by adding arbitrary values.

Avoid:

```css
margin-top: 17px;
color: #1278ff;
border-radius: 13px;
```

unless those values are part of the design system.

Prefer:

```css
space-md
color-primary
radius-md
```

The goal is consistency, not individual preference.

---

# 1.3 Design Tokens

All major visual decisions should be represented as tokens.

Examples:

## Colors

```css
--color-primary
--color-success
--color-warning
--color-danger
```

## Spacing

```css
--space-xs
--space-sm
--space-md
--space-lg
--space-xl
```

## Typography

```css
--font-heading
--font-body
--font-mono
```

## Other Tokens

- border radius
- shadows
- animation duration
- breakpoints
- z-index layers

---

# 2. Color System

Color should communicate meaning.

Do not use color simply because it looks attractive.

Every color should answer:

"What does this communicate?"

---

# 2.1 Semantic Colors

The application should define semantic colors.

---

## Primary

Used for:

- primary actions
- selected states
- important interactions

Examples:

- Save
- Create
- Continue

---

## Success

Used for:

- completed actions
- positive outcomes

Examples:

- Payment completed
- Saved successfully
- Approved

---

## Warning

Used for:

- attention required
- potential problems

Examples:

- Expiring subscription
- Missing information

---

## Danger

Used for:

- destructive actions
- failures
- irreversible operations

Examples:

- Delete
- Failed payment
- Data loss risk

---

## Information

Used for:

- explanations
- helpful context

Examples:

- New feature
- System notice

---

# 2.2 Never Use Color Alone

Never communicate meaning only through color.

Bad:

A red number means overdue.

Good:

```text
🔴 Overdue
```

or:

```text
Status: Overdue
```

with supporting styling.

---

# 2.3 Avoid Color Overload

Do not make every element visually loud.

Avoid:

- every button having a different color
- excessive badges
- decorative colored sections
- unnecessary gradients

A professional application usually has:

- neutral foundation
- one primary brand color
- semantic colors for states

---

# 3. Typography System

Typography creates hierarchy.

Do not use font size alone.

Hierarchy should use:

- size
- weight
- spacing
- contrast
- placement

---

# 3.1 Typography Levels

---

## Page Title

Purpose:

Identify the current page and task.

Example:

```text
Customer Details
```

---

## Section Heading

Purpose:

Organize related information.

Example:

```text
Billing Information
```

---

## Field Label

Purpose:

Identify controls.

Example:

```text
Email Address
```

---

## Body Text

Purpose:

Explain information.

Examples:

- descriptions
- instructions
- notes

---

## Supporting Text

Purpose:

Provide additional context.

Examples:

- timestamps
- metadata
- helper text

---

# 3.2 Avoid Typography Noise

Do not:

- make every heading large
- make every number oversized
- use too many font styles
- use decorative fonts unnecessarily

Typography should guide attention.

---

# 4. Spacing System

Spacing creates relationships.

Rule:

> Related things should be closer together. Unrelated things should have more separation.

---

# 4.1 Use a Spacing Scale

Use predefined spacing values.

Example:

```css
xs
sm
md
lg
xl
2xl
```

Do not invent random spacing values.

---

# 4.2 Forms Example

Bad:

```text
Name


Email


Phone


Address
```

The relationships are unclear.

Better:

```text
Personal Information

Name
Email
Phone


Address

Street
City
State
```

---

# 5. Surfaces and Depth

Depth communicates relationships.

The application should have intentional layers.

Example:

```text
Application Background

        ↓

Page Surface

        ↓

Content Section

        ↓

Interactive Element

        ↓

Overlay
```

---

# 5.1 Cards

Cards are useful for grouping related information.

Good uses:

- dashboards
- summaries
- customer overview
- settings groups
- related content

---

Do not use cards:

- around every small item
- instead of spacing
- as decoration

Bad:

```text
[Card]
Name

[Card]
Email

[Card]
Phone
```

Better:

```text
Customer Information

Name
Email
Phone
```

---

# 5.2 Elevation

Use shadows intentionally.

Higher elevation represents:

- dialogs
- dropdowns
- menus
- floating actions
- temporary interfaces

Do not add shadows everywhere.

---

# 6. Button System

Buttons communicate action priority.

---

# 6.1 Primary Button

Use for the main action.

Examples:

- Save
- Create
- Submit
- Confirm

Rule:

There should usually be one primary action per area.

---

# 6.2 Secondary Button

Used for alternatives.

Examples:

- Cancel
- Back
- Export

---

# 6.3 Danger Button

Used for destructive actions.

Examples:

- Delete
- Remove permanently

---

# 6.4 Tertiary Actions

Use for low-priority actions.

Examples:

- Learn more
- View details

---

# 6.5 Avoid Button Clutter

Bad:

```text
[Save]
[Export]
[Delete]
[Print]
[Email]
[Cancel]
```

Everything has equal importance.

Better:

```text
[Save]

More Actions ▼
```

---

# 7. Icons

Icons should support understanding.

Do not use icons as decoration.

---

# 7.1 Never Rely Only on Icons

Bad:

```text
[🗑]
```

Users must guess.

Better:

```text
[Delete]
```

or:

```text
[🗑 Delete]
```

---

# 7.2 Icon Consistency

Use consistent:

- icon library
- size
- alignment
- style

Do not mix random icon sets.

---

# 8. Badges and Status Indicators

Badges communicate state.

Good uses:

- status
- categories
- labels

Examples:

```text
Active
Pending
Paid
Overdue
```

Do not use badges:

- for every piece of information
- as decoration
- to make screens look busy

---

# 9. Empty States

Empty states are part of the design system.

Never show:

```text
No data
```

Provide:

1. What is empty
2. Why it is empty
3. What action can be taken

Example:

```text
No invoices yet.

Create your first invoice to begin tracking payments.

[Create Invoice]
```

---

# 10. Loading States

Loading is part of the experience.

Avoid:

- blank screens
- frozen pages
- unexplained waiting

Use:

- skeleton loaders
- progress indicators
- meaningful loading messages

---

# 11. Component Requirements

Every reusable component should define:

## Purpose

Why does this exist?

## When To Use

What problem does it solve?

## When Not To Use

When is another pattern better?

## States

Examples:

- default
- loading
- disabled
- error
- success

## Accessibility

Required behavior.

---

# 12. Preventing Design Drift

Before creating a new component:

Ask:

1. Does this already exist?
2. Can an existing component handle this?
3. Will this appear more than once?
4. Should this become part of the design system?

---

# Final Principle

The design system exists to remove unnecessary decisions.

Developers should spend less time asking:

"What color should this button be?"

and more time asking:

"How does this help the user complete their goal?"
