# UX Engineering Handbook

# 07 - Engineering and Component Standards

Version: 1.0

---

# Purpose

Good UX depends on good engineering foundations.

A consistent user experience requires:

- reusable components
- predictable architecture
- centralized behavior
- maintainable code
- clear ownership of logic

The goal is not only to make code work.

The goal is to create a system that remains easy to improve.

---

# 1. Engineering Principles

## 1.1 Build Systems, Not Screens

Avoid building isolated pages.

A page should be composed from reusable patterns.

Bad:

```text
CustomerPage.jsx
    - custom button
    - custom modal
    - custom form validation
    - custom notifications
```

Better:

```text
CustomerPage

    ↓

Shared Components

    Button
    FormField
    Modal
    DataTable
    NotificationSystem
```

---

# 1.2 Reuse Before Creating

Before creating a new component:

Ask:

1. Does this already exist?
2. Can an existing component be extended?
3. Is this truly a new pattern?
4. Will this be used again?

Avoid duplicate implementations.

---

# 1.3 Components Should Have One Purpose

A component should have a clear responsibility.

Good:

```tsx
<CustomerStatusBadge />
```

Bad:

```tsx
<CustomerEverythingComponent />
```

Large components become difficult to maintain.

---

# 2. Component Design Standards

Every reusable component should define:

## Purpose

Why does this component exist?

---

## Usage

When should developers use it?

---

## Restrictions

When should developers not use it?

---

## States

Components should define:

- default
- loading
- disabled
- error
- success
- empty

---

## Accessibility

Components must define:

- keyboard behavior
- labels
- focus behavior
- screen reader support

---

# 3. Component Hierarchy

Prefer layers.

Example:

```text
Application

↓

Feature Components

↓

Shared Components

↓

UI Primitives

↓

Design Tokens
```

---

# 3.1 UI Primitives

Examples:

```tsx
Button

Input

Dialog

Tooltip

Card

Badge
```

These should be stable and rarely changed.

---

# 3.2 Feature Components

Examples:

```tsx
CustomerCard

InvoiceTable

PaymentHistory
```

These combine primitives for business purposes.

---

# 4. Avoid Logic Duplication

Do not repeat:

- validation
- formatting
- permissions
- API calls
- error handling

---

Bad:

```tsx
if (!email) {
  showError();
}
```

copied into ten pages.

---

Better:

```tsx
validateCustomerEmail()
```

one shared implementation.

---

# 5. State Management

State should live at the correct level.

---

# Local State

Use for:

- UI toggles
- temporary input
- component behavior

Examples:

```text
Modal open
Dropdown selected
Input value
```

---

# Shared State

Use for:

- user session
- application settings
- shared filters

---

# Server State

Use appropriate patterns for:

- API data
- caching
- synchronization
- loading states

---

# 6. Data Fetching

Data fetching should be consistent.

Every request should handle:

- loading
- success
- empty
- error

---

Avoid:

```tsx
const data = await fetch()
```

with no error handling.

---

Prefer:

```text
Request

↓

Loading State

↓

Success State

↓

Error State
```

---

# 7. API Boundaries

Frontend should not understand backend implementation details.

Avoid exposing:

- database structure
- internal services
- infrastructure details

---

Prefer user-focused APIs.

Bad:

```json
{
  "customer_tbl_id": 123,
  "fk_status_code": 4
}
```

Better:

```json
{
  "customerId": 123,
  "status": "active"
}
```

---

# 8. Error Handling Architecture

Error handling should be centralized.

Provide:

- consistent messages
- logging
- retry behavior
- user feedback

---

Avoid:

Every developer creating:

```tsx
alert(error.message)
```

---

Use:

```text
Central Error Handler

↓

User Message

↓

Developer Logging
```

---

# 9. Notification Architecture

Notifications should come from one system.

Avoid:

Page A:

```text
Custom Toast
```

Page B:

```text
Different Toast
```

Page C:

```text
Browser Alert
```

---

Use:

```tsx
notification.success()

notification.error()
```

with centralized styling.

---

# 10. Forms Architecture

Forms should use shared patterns.

Required:

- consistent fields
- validation
- error messages
- submission states
- accessibility

---

Prefer:

```tsx
<FormField>
  <Input />
</FormField>
```

over:

```tsx
<label>
<input>
<span>
```

repeated everywhere.

---

# 11. Type Safety

Types should improve confidence.

Use types to define:

- component contracts
- API responses
- application state

Avoid:

```typescript
any
```

unless there is a documented reason.

---

# 12. Naming Standards

Names should describe intent.

Good:

```typescript
customerStatus
invoiceTotal
hasPermission
```

Bad:

```typescript
data1
temp
obj
value
```

---

# 13. Comments

Comments should explain:

- why something exists
- unusual decisions
- constraints

Do not comment obvious code.

Bad:

```typescript
// Increment counter

counter++;
```

Good:

```typescript
// Delay retry to avoid overwhelming external API.
```

---

# 14. Testing Expectations

Critical UX behavior should be tested.

Examples:

- form validation
- permissions
- error states
- loading states
- navigation
- destructive actions

---

# 15. AI Coding Standards

When using AI-assisted development:

AI should:

- follow existing patterns
- inspect related components
- avoid creating duplicates
- explain architectural decisions
- identify missing edge cases

AI should not:

- invent new UI patterns
- add random dependencies
- replace architecture without approval

---

# 16. Refactoring Rules

Refactor when:

- duplication appears
- components become too large
- patterns repeat
- UX becomes inconsistent

Do not prematurely abstract.

A pattern should usually exist more than once before becoming a shared component.

---

# 17. Definition of Production Quality

Code is not complete when:

- it compiles
- the happy path works

It is complete when:

- errors are handled
- loading is handled
- permissions are handled
- accessibility is considered
- mobile behavior is considered
- UX is consistent

---

# Final Principle

Great UX requires great engineering.

The interface users experience is the result of the architecture developers create.
