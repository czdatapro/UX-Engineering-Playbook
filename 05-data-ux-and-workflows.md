# UX Engineering Handbook

# 05 - Data UX and Workflows

Version: 1.0

---

# Purpose

Applications are often built around data.

However, users do not think in terms of:

- database tables
- records
- foreign keys
- columns

Users think in terms of:

- finding information
- completing tasks
- making decisions
- taking action

The goal of data UX is to make complex information understandable and actionable.

---

# 1. Data Presentation Principles

Data should answer:

- What is important?
- What requires attention?
- What action should I take?

Do not display data simply because it exists.

---

# 2. Data Density

More data is not always better.

Avoid overwhelming users.

A good interface balances:

- amount of information
- readability
- speed of scanning
- available actions

---

# Bad Example

A table showing:

- 40 columns
- internal IDs
- technical fields
- rarely used metadata

Users must search for what matters.

---

# Better

Show:

Primary information first.

Secondary information:

- available through details
- expandable sections
- secondary views

---

# 3. Tables

Tables are powerful for comparing multiple records.

Use tables when users need:

- scanning
- comparison
- sorting
- filtering
- bulk actions

---

# 3.1 Table Requirements

Tables should provide:

- clear column names
- meaningful ordering
- sorting where useful
- filtering where useful
- pagination or virtualization
- empty states
- loading states
- error states

---

# 3.2 Column Rules

Prioritize columns by importance.

Example:

Good:

```text
Customer Name
Status
Balance
Last Activity
Actions
```

Less useful:

```text
ID
Created By ID
Database Timestamp
Internal Flag
```

---

# 3.3 Avoid Horizontal Scrolling

Horizontal scrolling hides information.

If a table requires many columns:

Consider:

- column customization
- detail pages
- expandable rows
- summary views

---

# 4. Table Actions

Actions should be obvious.

---

# Good

```text
Customer Name

John Smith

Actions:
[View] [Edit] ▼
```

---

# Bad

Hidden actions requiring users to discover icons.

---

# 4.1 Row Actions

Use row actions for:

- common operations
- record-specific tasks

Examples:

- View
- Edit
- Archive

---

# 4.2 Bulk Actions

Bulk actions should appear only when records are selected.

Example:

Before selection:

```text
Customers
```

After selection:

```text
3 customers selected

[Export]
[Archive]
[Delete]
```

---

# 5. Search

Search should help users find information quickly.

---

# 5.1 Search Requirements

A good search should provide:

- clear input
- useful results
- no-result guidance
- filters when needed
- preserved search state

---

# Bad Empty Search Result

```text
No results.
```

---

# Better

```text
No customers found.

Try:
- checking spelling
- removing filters
- searching another term
```

---

# 5.2 Search Behavior

Search should:

- tolerate common mistakes
- support relevant fields
- respond quickly
- show useful matches

---

# 6. Filtering

Filters help users reduce large datasets.

---

# Filter Rules

Good filters:

- represent real user questions
- are easy to understand
- show active selections

---

Example:

```text
Status: Active
Date: Last 30 days
Type: Customer
```

---

# 6.1 Filter Visibility

Users should know when filtering is active.

Bad:

Hidden filters producing unexpected results.

Good:

```text
Filters:

Status: Active ×
Region: East ×
```

---

# 6.2 Clear Filters

Always provide:

```text
Clear all filters
```

---

# 7. Sorting

Sorting should support user decisions.

Good examples:

- newest first
- highest amount
- alphabetical order
- priority

---

Avoid meaningless sorting.

Example:

```text
Sort by Database ID
```

Users rarely care.

---

# 8. Pagination

Pagination is useful when datasets are large.

Provide:

- current page
- total results when available
- navigation controls
- preserved filters

---

# Avoid Losing Context

User:

```text
Page 5
Status: Active
```

Opens a record.

Returns.

Should still see:

```text
Page 5
Status: Active
```

---

# 9. Empty States

Empty states are opportunities to guide users.

---

# Bad

```text
No data
```

---

# Good

```text
No invoices yet.

Create your first invoice to begin tracking payments.

[Create Invoice]
```

---

# Empty State Types

## First Use

User has never created anything.

Explain:

- what this area does
- why it matters
- how to start

---

## No Results

Search or filters returned nothing.

Explain:

- why
- what to try next

---

## No Permission

User cannot access information.

Explain:

- why
- who can help

---

# 10. Dashboards

Dashboards should support decisions.

Do not create dashboards that only display numbers.

---

# Good Dashboard

Answers:

- What needs attention?
- What changed?
- What action should I take?

---

# Bad Dashboard

Contains:

- dozens of metrics
- equal visual weight
- no clear priority

---

# 10.1 KPI Cards

KPI cards should be used carefully.

Good:

```text
Revenue

$125,400

↑ 12% this month
```

---

Bad:

```text
[125,400]
[4,500]
[300]
[72]
[19]
[8]
```

Numbers without meaning create noise.

---

# 11. Master Detail Pattern

For complex records, use:

```text
List

    ↓

Selected Record

    ↓

Details / Actions
```

Example:

```text
Customers

John Smith

Details:
- Contact
- Billing
- History
- Documents
```

---

# 12. Workflows

Workflows should guide users through tasks.

---

# 12.1 Clear Starting Point

Users should know:

"What do I do first?"

---

# 12.2 Clear Progress

For long processes:

Show:

- current step
- completed steps
- remaining steps

---

# 12.3 Avoid Dead Ends

Every workflow should have:

- next action
- previous action
- cancel option when appropriate

---

# 13. Destructive Data Operations

For:

- delete
- bulk delete
- irreversible changes

Provide:

- confirmation
- impact explanation
- permission checks

---

# 14. Data Formatting

Be consistent.

Examples:

Dates:

```text
Jan 15, 2026
```

Currency:

```text
$1,250.00
```

Numbers:

```text
1,250
```

---

# 15. Technical Data

Do not expose technical information unless users need it.

Avoid displaying:

- database IDs
- internal codes
- system states

unless they support a real workflow.

---

# Final Principle

Data should help users make decisions.

Do not show users the database.

Show them what they need to accomplish their goals.
