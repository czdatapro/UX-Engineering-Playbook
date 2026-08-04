# UX Engineering Handbook

# 06 - Accessibility, Performance, and Security UX

Version: 1.0

---

# Purpose

A professional application must work for all users.

UX quality is not only visual design.

It includes:

- accessibility
- performance perception
- security communication
- reliability
- user confidence

A fast application that excludes users is not a quality application.

---

# 1. Accessibility Principles

Accessibility is not an optional enhancement.

It is part of the core user experience.

The application should support:

- keyboard users
- screen readers
- users with visual limitations
- users with motor limitations
- users with cognitive differences

---

# 2. Semantic HTML

Use HTML elements according to their meaning.

Good:

```html
<button>
  Save
</button>
```

Bad:

```html
<div onclick="save()">
  Save
</div>
```

Semantic elements provide:

- accessibility
- keyboard support
- browser behavior
- better maintainability

---

# 3. Keyboard Navigation

Everything important must work without a mouse.

Users should be able to:

- navigate
- activate controls
- complete forms
- close dialogs
- move through menus

---

# 3.1 Focus Management

Focus should always be intentional.

Examples:

After opening a modal:

```text
Focus moves into the modal.
```

After closing:

```text
Focus returns to the triggering element.
```

After validation failure:

```text
Focus moves to the first invalid field.
```

---

# 4. Forms Accessibility

Every form field requires:

- accessible label
- clear instructions
- error association
- keyboard support

---

Good:

```html
<label for="email">
  Email Address
</label>

<input id="email">
```

---

Bad:

```html
<input placeholder="Email">
```

---

# 5. Color and Contrast

Never rely only on color.

Bad:

```text
Green = good
Red = bad
```

Users may not perceive color differences.

---

Good:

```text
✓ Approved

⚠ Requires Review

✕ Failed
```

with supporting colors.

---

# 6. Screen Reader Support

Important information must be announced.

Examples:

- form errors
- successful saves
- loading completion
- dynamic updates

---

# 7. Interactive Element Rules

All interactive elements need:

- clear purpose
- visible state
- keyboard access
- appropriate labels

---

# Icon-Only Buttons

Icon-only buttons require accessible labels.

Bad:

```tsx
<IconButton>
  <TrashIcon />
</IconButton>
```

---

Good:

```tsx
<IconButton aria-label="Delete customer">
  <TrashIcon />
</IconButton>
```

---

# 8. Responsive Accessibility

Accessibility applies across devices.

Review:

- touch targets
- zoom behavior
- mobile navigation
- keyboard behavior
- screen orientation

---

# 9. Performance Experience

Performance is part of UX.

Users do not experience milliseconds.

They experience:

- waiting
- uncertainty
- frustration

---

# 10. Loading States

Never leave users wondering.

Avoid:

```text
Blank screen
```

---

Use:

## Skeleton Loading

For:

- pages
- tables
- cards

---

## Progress Indicators

For:

- uploads
- exports
- long operations

---

## Loading Messages

For:

- background operations

Example:

```text
Generating report...
```

---

# 11. Perceived Performance

The application should feel responsive.

Techniques:

- optimistic updates when safe
- immediate button feedback
- progressive loading
- cached data
- background processing

---

# 12. Avoid Blocking Interfaces

Bad:

User clicks save.

Entire application freezes.

---

Better:

User sees:

```text
Saving...
```

and can continue when appropriate.

---

# 13. Error Resilience

Applications fail.

The UX should handle failure gracefully.

Provide:

- retry options
- preserved data
- useful messages
- recovery paths

---

# 14. Security UX

Security should protect users without unnecessary confusion.

---

# 14.1 Authentication States

Clearly communicate:

## Logged Out

Example:

```text
Your session has expired.

Please sign in again.
```

---

## Unauthorized

Example:

```text
You do not have permission to view this page.
```

---

## Forbidden Action

Example:

```text
You can view this record but cannot edit it.
```

---

# 15. Never Reveal Sensitive Technical Details

Do not expose:

- stack traces
- database errors
- server paths
- internal IDs
- infrastructure details

Users need:

- understandable explanation
- next action

Developers need:

- logs
- monitoring
- debugging information

---

# 16. Permission Design

Users should understand:

- what they can do
- what they cannot do
- why

---

Bad:

Button disappears.

User wonders:

"Why is this missing?"

---

Better:

Button exists but explains:

```text
Edit

You do not have permission to edit this record.
```

---

# 17. Confirmation For Risky Actions

Sensitive actions require confirmation.

Examples:

- deleting data
- changing permissions
- exporting private information
- changing billing settings

---

# 18. Session Management

Handle session expiration gracefully.

Avoid:

User finishes a long form.

Clicks save.

Suddenly:

```text
401 Unauthorized
```

---

Better:

```text
Your session expired.

Your changes have been saved locally.

Please sign in again.
```

---

# 19. Accessibility Testing Checklist

Verify:

## Keyboard

- Can all actions be completed?
- Is focus visible?

## Screen Reader

- Are labels meaningful?
- Are changes announced?

## Visual

- Is contrast sufficient?
- Is color independent?

## Mobile

- Are controls usable?
- Are touch targets large enough?

---

# 20. Performance Checklist

Verify:

- no unnecessary loading
- clear states
- responsive interactions
- optimized assets
- reasonable bundle size
- graceful failures

---

# Final Principle

A professional application respects the user's time, abilities, and trust.

Accessibility, performance, and security are not separate features.

They are part of the user experience.
