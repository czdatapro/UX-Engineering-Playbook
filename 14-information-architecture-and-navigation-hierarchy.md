# UX Engineering Handbook

# 14 - Information Architecture and Navigation Hierarchy

Version: 1.0

---

# Purpose

A professional application should not make users search through endless pages.

The interface should reflect how users think about their work.

Good information architecture creates:

- predictable navigation
- clear mental models
- faster workflows
- easier learning
- better scalability

---

# 1. Core Principle

## Do Not Use Scrolling As Navigation

A long page containing unrelated sections is not good organization.

Scrolling should reveal more information about the same topic.

Scrolling should not replace navigation.

---

# Bad

```text
Settings

Profile

Security

Billing

Users

Permissions

Integrations

API Keys

Notifications

Audit Logs

(continue scrolling)
```

The user must search visually instead of navigating.

---

# Good

```text
Settings

Organization

Access Control

Security

Integrations

Billing
```

Each area has a clear purpose.

---

# 2. Application Hierarchy

A well-designed application follows this structure:

```
Application

↓

Primary Navigation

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

Each level has a specific responsibility.

---

# 3. Sidebar Navigation

The sidebar is for major areas of the application.

Use it for:

- business domains
- major workflows
- primary categories

Examples:

```text
Dashboard

Customers

Invoices

Reports

Settings
```

---

# Sidebar Rules

A sidebar item should represent:

- a major concept
- a user goal
- a recurring workflow

---

# Bad Sidebar

```text
Customers

Create Customer

Search Customers

Customer Notes

Customer Export

Customer Settings
```

These are page actions, not navigation areas.

---

# Good Sidebar

```text
Customers

Invoices

Reports

Settings
```

---

# 4. Pages

A page should have a clear purpose.

A user should be able to answer:

"What am I here to accomplish?"

---

# Bad

```text
Customer Page

Everything about customers:
- details
- invoices
- payments
- documents
- notes
- history
- permissions
- settings
```

---

# Good

```text
Customer Details

Tabs:

Overview
Billing
Documents
Activity
```

---

# 5. Tabs

Tabs organize closely related views of the same object.

Use tabs when:

- the user is staying within the same context
- the sections share a common identity
- switching views is frequent

---

Example:

```text
Customer: Acme Corporation

Overview
Contacts
Invoices
Documents
Activity
```

---

# Do Not Use Tabs For

Unrelated features.

Bad:

```text
Customer

Overview
Invoices
Settings
Reports
Admin Tools
```

These represent different areas.

---

# 6. Sections

Sections organize related information inside a page or tab.

Good:

```text
Customer Overview

Account Information

Contact Information

Recent Activity
```

---

Bad:

```text
Customer Overview

Account Information

Random Billing Section

Random Integration Section

Random Security Section
```

---

# 7. One Page, One Primary Purpose

Every page should have one main goal.

Examples:

Good:

```text
Create Invoice
```

Good:

```text
Manage Customers
```

Good:

```text
Configure Organization Settings
```

---

Bad:

```text
Company Management Center
```

containing:

- users
- billing
- branding
- API keys
- reports
- permissions

---

# 8. Domain-Based Organization

Navigation should follow real-world concepts.

Users think in domains:

```text
Customers

Payments

Employees

Inventory
```

Not technical structures:

```text
Database

Tables

Modules

Entities
```

---

# 9. Settings Organization

Settings commonly become a dumping ground.

Avoid:

```text
Settings

Everything
```

---

Use categories:

```text
Settings

Organization

Users & Permissions

Security

Notifications

Integrations

Billing
```

---

# 10. Avoid Deep Navigation

Do not create unnecessary levels.

Bad:

```text
Settings

 > Organization

   > Advanced

      > Preferences

         > Email
```

Users get lost.

---

Prefer:

```text
Settings

Organization

Email Preferences
```

---

# 11. URL Structure

URLs should reflect navigation.

Good:

```text
/customers

/customers/123

/customers/123/invoices
```

---

Bad:

```text
/app/page?id=123&type=customer
```

---

# 12. Navigation And Permissions

Navigation should respect permissions.

Users should not see areas they cannot access.

However:

Do not hide important restrictions without explanation.

---

# 13. Navigation And Empty States

Empty data should not remove navigation.

Example:

No customers:

Still show:

```text
Customers

Search
Filters
Table Structure

No customers yet

[Create Customer]
```

---

# 14. Decision Guide

When deciding where something belongs:

Ask:

## Is this a major business area?

Use:

Sidebar item

---

## Is this another view of the same object?

Use:

Tab

---

## Is this related information on the same task?

Use:

Section

---

## Is this a single piece of information?

Use:

Field

---

# 15. AI Development Rule

AI must not create:

- giant pages
- endless scrolling settings pages
- unrelated sections grouped together
- unnecessary tabs

Before creating navigation, identify:

- user goals
- domain boundaries
- relationships between concepts

---

# Final Principle

Good navigation makes the application feel smaller.

Users should always know:

- where they are
- why they are there
- where to go next

The interface should guide users, not make them search.
