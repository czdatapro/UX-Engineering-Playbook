# UX Engineering Handbook

# 02 - Layout, Navigation, and Responsive Design

Version: 1.0

---

# Purpose

Application layout determines how users understand the product.

A good layout answers:

- Where am I?
- Where can I go?
- What can I do here?
- What information matters most?
- How do I complete my task?

The layout should reduce navigation effort and create a predictable experience.

---

# 1. Application Shell

All pages should exist within a consistent application shell.

The shell should provide:

- global navigation
- user/account controls
- application context
- notifications
- consistent page structure

Recommended structure:

```text
Application

├── Global Header
│
├── Navigation
│
├── Page Container
│     │
│     ├── Page Header
│     │
│     ├── Main Content
│     │
│     └── Secondary Content
│
└── Global Services
      │
      ├── Notifications
      ├── Dialogs
      └── Error Handling
```

---

# 2. Page Structure

Every page should follow a predictable structure.

Recommended:

```text
Page Header

    Title

    Description / Context

    Primary Action


Main Content

    Sections

    Data

    Forms


Secondary Actions

    Less common operations
```

---

# 2.1 Page Header

Every major page should clearly communicate:

## What is this?

Example:

```text
Customer Details
```

---

## What can I do?

Example:

```text
[Edit Customer]
```

---

## What context matters?

Example:

```text
Acme Corporation
Active Customer Since 2024
```

---

# 2.2 Avoid Random Page Layouts

Do not create every page differently.

Bad:

Page A:

```text
Title
Buttons
Table
```

Page B:

```text
Buttons
Image
Title
Random Content
```

Good:

All pages follow the same structure.

---

# 3. Navigation Principles

Navigation should answer:

- Where can I go?
- Where am I?
- What section am I currently using?

---

# 3.1 Navigation Labels

Labels should describe user goals.

Good:

```text
Customers
Invoices
Reports
Settings
```

Bad:

```text
Entities
Transactions
Analytics Engine
Configuration
```

Avoid internal technical language.

---

# 3.2 Active State

The current location must always be obvious.

Users should never ask:

"Where am I?"

Use:

- active navigation highlight
- page title
- breadcrumbs when needed

---

# 3.3 Avoid Deep Navigation

Avoid structures like:

```text
Settings

  Advanced

    Organization

      Billing

        Payment Rules

          Tax Settings
```

Too much depth increases confusion.

Prefer:

- grouped sections
- tabs
- contextual pages

---

# 4. Sidebar Design

Sidebars are useful for primary application areas.

Good sidebar items:

- Customers
- Orders
- Billing
- Reports
- Settings

---

# 4.1 Sidebar Rules

Sidebars should:

- group related features
- remain predictable
- show active location
- support collapsing when useful

---

# 4.2 Collapsed Sidebar

When collapsed:

Icons alone are not enough.

Provide:

- tooltips
- accessible labels
- active state indicators

Bad:

```text
[?]
[$]
[#]
```

Users should not memorize symbols.

---

# 4.3 Sidebar Size

Avoid extremely wide navigation.

The sidebar should support navigation, not consume the workspace.

---

# 5. Header Design

The header is for global actions.

Examples:

- search
- notifications
- account menu
- organization switcher
- help

Do not place random feature actions in the header.

---

# 6. Tabs

Tabs are for related views of the same object.

Good:

```text
Customer

Overview | Contacts | Billing | Documents
```

---

# 6.1 When NOT To Use Tabs

Do not use tabs for:

- primary navigation
- unrelated features
- long workflows
- hiding large amounts of content

Bad:

```text
Customers | Reports | Settings | Billing | Admin
```

These are navigation items, not tabs.

---

# 6.2 Tab Rules

Tabs should:

- show active state
- support keyboard navigation
- preserve context
- work on mobile

Avoid excessive tabs.

If there are many tabs:

Consider:

- grouping
- secondary navigation
- progressive disclosure

---

# 7. Breadcrumbs

Breadcrumbs are useful when hierarchy matters.

Example:

```text
Customers
 >
Acme Corporation
 >
Invoice #1234
```

Use when:

- users navigate deeply
- context is important

Avoid unnecessary breadcrumbs on simple applications.

---

# 8. Drawers, Modals, and Pages

Choosing the correct container matters.

---

# 8.1 Modal

Use for:

- decisions
- confirmations
- short focused tasks

Examples:

- Delete confirmation
- Quick edit
- Confirmation step

Avoid putting large workflows inside modals.

---

# 8.2 Drawer

Use for:

- contextual information
- quick editing
- secondary details

Examples:

- View customer details
- Edit a small section

---

# 8.3 Full Page

Use for:

- complex workflows
- long forms
- multi-step processes
- large amounts of information

---

# 9. Responsive Design

Mobile is not a smaller desktop.

Responsive design means adapting the experience.

---

# 9.1 Desktop

Desktop can use:

- sidebars
- multiple columns
- expanded tables
- advanced controls

---

# 9.2 Tablet

Review:

- navigation
- content density
- touch targets

---

# 9.3 Mobile

Prioritize:

- primary actions
- readable content
- simple navigation

Consider:

- bottom navigation
- collapsible sections
- simplified tables
- stacked layouts

---

# 10. Mobile Navigation

Mobile navigation should prioritize frequent actions.

Options:

## Bottom Navigation

Good for:

- few primary areas
- frequent switching

---

## Hamburger Menu

Good for:

- many sections
- secondary navigation

---

## Avoid

Do not hide critical features behind difficult navigation.

---

# 11. Mobile Forms

Forms must be redesigned for mobile.

Ensure:

- inputs are large enough
- labels remain visible
- errors are visible
- buttons are reachable
- keyboard does not hide important information

Avoid:

- tiny controls
- desktop layouts squeezed onto phones

---

# 12. Mobile Tables

Large desktop tables usually do not work on mobile.

Consider:

Instead of:

```text
| Name | Email | Address | Status | Date |
```

Use:

```text
Customer Card

Name
Email
Status

View Details →
```

Other options:

- expandable rows
- priority columns
- detail pages

---

# 13. State Preservation

Users should not lose context.

Preserve when appropriate:

- filters
- sorting
- pagination
- search terms
- selected records
- scroll position

Examples:

User opens customer list.

Filters:

```text
Status: Active
```

They open a customer and return.

The filter should still exist.

---

# 14. Layout Components

Create reusable layout primitives.

Examples:

```tsx
<AppShell />

<PageHeader />

<ContentSection />

<TabNavigation />

<DataLayout />

<EmptyState />

<LoadingState />
```

Do not allow every page to invent its own structure.

---

# Final Principle

Good layout reduces thinking.

Users should spend their time completing tasks, not figuring out how the application is organized.
