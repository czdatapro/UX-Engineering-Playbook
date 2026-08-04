# UX Engineering Handbook

## Purpose

This repository contains the UX and frontend engineering standards for building a consistent, professional, production-quality application experience.

This handbook defines how the application should:

- communicate with users
- handle errors
- present information
- organize workflows
- structure layouts
- provide feedback
- remain accessible
- scale consistently

This is not only a design guide.

It is a shared operating standard between:

- Product
- Design
- Frontend Engineering
- Backend Engineering
- QA
- AI Coding Assistants

---

# How To Use This Handbook

## For Claude Code

Claude Code should treat this handbook as the UX acceptance criteria for all frontend work.

Before implementing any feature:

1. Review the relevant handbook sections.
2. Follow existing component patterns.
3. Prefer reusable solutions.
4. Avoid creating new UX patterns without justification.
5. Identify related UX issues beyond the immediate request.

Claude should act as:

- Senior Product Designer
- UX Engineer
- Frontend Architect

The goal is not only to make features function.

The goal is to make features:

- intuitive
- consistent
- accessible
- maintainable
- predictable

---

# For Developers

Before creating UI, ask:

## Does this already exist?

Check existing:

- components
- hooks
- services
- layouts
- patterns

Do not create duplicates.

---

## Is the user experience clear?

Consider:

- What is the user trying to accomplish?
- What information do they need?
- What feedback do they receive?
- What happens when something fails?
- Can they recover?

---

## Does this scale?

Avoid:

- one-off components
- page-specific styling
- duplicate validation
- custom notifications
- inconsistent layouts

---

# Handbook Structure

## 00 - Purpose and Principles

Defines the philosophy behind the system.

Topics:

- user-first design
- cognitive load
- feedback
- consistency
- recovery

---

## 01 - Design System and Visual Language

Defines:

- colors
- typography
- spacing
- surfaces
- depth
- components
- visual hierarchy

---

## 02 - Layout, Navigation, and Responsive Design

Defines:

- application shell
- headers
- sidebars
- tabs
- breadcrumbs
- mobile behavior

---

## 03 - Forms, Validation, and Data Entry

Defines:

- form structure
- required fields
- validation
- input behavior
- error placement

---

## 04 - Feedback, Notifications, and Error Handling

Defines:

- toast usage
- dialogs
- alerts
- server errors
- network errors
- loading states

---

## 05 - Data UX and Workflows

Defines:

- tables
- search
- filtering
- sorting
- bulk actions
- workflows

---

## 06 - Accessibility, Performance, and Security UX

Defines:

- accessibility requirements
- performance perception
- security interactions

---

## 07 - Engineering and Component Standards

Defines:

- reusable architecture
- component rules
- service patterns
- implementation standards

---

## 08 - UX Audit Checklist

Defines:

- review process
- severity levels
- acceptance criteria

---

# Core Rules

## Never

Do not:

- use browser `alert()`
- use browser `confirm()`
- use browser `prompt()`
- create random notification styles
- duplicate existing components
- hide important errors
- expose technical errors to users
- make every element visually important
- design desktop-only experiences

---

## Always

Always:

- provide feedback
- preserve user input
- explain errors clearly
- use reusable components
- consider mobile
- consider accessibility
- make the next action obvious

---

# Component Philosophy

The design system should encode decisions.

Prefer:

```tsx
<PrimaryButton>
  Save
</PrimaryButton>
```

over:

```tsx
<button className="blue-button">
  Save
</button>
```

Components should enforce:

- consistency
- accessibility
- behavior
- styling
- interaction rules

---

# Adding New Patterns

Before introducing a new pattern, ask:

1. Does an existing pattern solve this?
2. Will this be used more than once?
3. Does it improve the user experience?
4. Does it belong in the design system?

New patterns should improve the entire application.

---

# Updating This Handbook

This handbook should evolve with the product.

Update it when:

- new UX patterns are introduced
- repeated problems are discovered
- accessibility requirements change
- new components become standard

The goal is continuous improvement.

---

# Definition of Done

A feature is complete when:

- It works technically.
- Users understand it.
- Feedback is clear.
- Errors are recoverable.
- The experience is consistent.
- It works across devices.
- It meets accessibility standards.

---

# Final Principle

Good software does not make users adapt to the system.

Good software adapts to the user.
