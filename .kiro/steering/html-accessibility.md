---
inclusion: fileMatch
fileMatchPattern: ['**/*.html', '**/*.jsx', '**/*.tsx', '**/*.vue']
---

# HTML Accessibility Guidelines

Always use semantic HTML elements for their intended purpose. This provides built-in keyboard accessibility, screen reader support, and better maintainability.

## Semantic HTML Rules

### Use the Right Element for the Job

- Use `<button>` for buttons, not `<div>` or `<span>` with click handlers
- Use `<a>` for navigation links with proper URLs, not for button-like actions
- Use `<h1>`-`<h6>` for headings, not styled `<span>` or `<div>` elements
- Use `<p>` for paragraphs, `<ul>`/`<ol>` for lists
- Never use `<br>` tags to create visual spacing or structure

### Document Structure

Use semantic sectioning elements:

```html
<header>
  <h1>Page Title</h1>
</header>

<nav>
  <!-- Navigation links -->
</nav>

<main>
  <article>
    <h2>Article Title</h2>
    <!-- Content -->
  </article>
  
  <aside>
    <!-- Related content -->
  </aside>
</main>

<footer>
  <!-- Footer content -->
</footer>
```

Ensure source order is logical - screen readers read content in DOM order, not visual order.

## Interactive Elements

### Buttons

```html
<!-- GOOD: Native button with keyboard support -->
<button>Click me</button>

<!-- BAD: Div without keyboard accessibility -->
<div onclick="...">Click me</div>
```

If you must use a non-button element (rare), add:
- `tabindex="0"` to make it keyboard focusable
- `role="button"` for screen readers
- Keyboard event handlers for Enter/Space keys

### Links

```html
<!-- GOOD: Descriptive link text -->
<a href="whales.html">Find out more about whales</a>

<!-- BAD: Generic link text -->
<a href="whales.html">click here</a>
```

- Never use `<a href="#" onclick="...">` for buttons - use `<button>` instead
- Never use `href="javascript:void(0)"` - this breaks navigation and bookmarking
- Link text must be descriptive when read out of context
- External links should indicate they open in new window: `(opens in new window)`
- File download links should indicate file type: `(PDF)`, `(PowerPoint)`

### Link Contrast Requirements

- Link vs background: 4.5:1 minimum contrast
- Link vs surrounding text: 3:1 minimum contrast
- Don't rely on color alone to distinguish links

## Form Controls

### Labels

Always associate labels with inputs using `for` and `id`:

```html
<!-- GOOD: Properly associated label -->
<label for="name">Full name:</label>
<input type="text" id="name" name="name" />

<!-- BAD: No association -->
Fill in your name: <input type="text" name="name" />
```

Benefits:
- Screen readers announce the label with the input
- Clicking the label focuses the input (larger hit area)
- Required for accessibility compliance

## Images

### Alt Text Rules

```html
<!-- Content image: descriptive alt text -->
<img src="chart.png" alt="Bar chart showing 40% increase in sales from Q1 to Q2" />

<!-- Decorative image: empty alt -->
<img src="decorative-border.png" alt="" />

<!-- Complex image: use aria-describedby -->
<img src="diagram.png" alt="System architecture" aria-describedby="diagram-desc" />
<p id="diagram-desc">Detailed description of the architecture...</p>
```

Alt text guidelines:
- Describe what the image conveys, not what it looks like
- Keep it concise but complete
- Context matters - same image may need different alt text in different contexts
- Never include "image of" or "picture of" - screen readers already announce it's an image
- For decorative images, use `alt=""` or CSS backgrounds
- Never put text content inside images

### Figures

```html
<figure>
  <img src="photo.png" alt="Brief description" aria-describedby="caption-id" />
  <figcaption id="caption-id">
    Detailed caption text
  </figcaption>
</figure>
```

## Tables

Use proper table markup for data tables:

```html
<table>
  <caption>Student Information</caption>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Age</th>
      <th scope="col">Grade</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Alice</td>
      <td>15</td>
      <td>10th</td>
    </tr>
  </tbody>
</table>
```

Requirements:
- Use `<th>` for headers with `scope="col"` or `scope="row"`
- Use `<caption>` to describe the table
- Never use tables for layout

## Keyboard Accessibility

### Tab Index

- `tabindex="0"`: Makes element keyboard focusable in natural tab order
- `tabindex="-1"`: Allows programmatic focus only (e.g., for JavaScript focus management)
- Positive values: Avoid - creates confusing tab order

### Focus Management

- All interactive elements must be keyboard accessible
- Focus order should follow logical reading order
- Visible focus indicators are required (don't remove outline without replacement)

## Content Guidelines

### Clear Language

- Avoid unnecessary jargon and slang
- Expand abbreviations on first use, then use `<abbr>` tag
- Write "5 to 7" instead of "5–7" (dashes confuse screen readers)
- Expand dates: "January" not "Jan"

### Skip Links

Add skip navigation link as first focusable element:

```html
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  <header>...</header>
  <nav>...</nav>
  <main id="main-content">...</main>
</body>
```

### Interactive Element Spacing

Space interactive elements adequately (use margin) to prevent accidental activation by users with motor control issues.

## Common Mistakes to Avoid

1. Using `<div>` or `<span>` for buttons or links
2. Missing or incorrect form labels
3. Images without alt text (or with meaningless alt text)
4. Using color alone to convey information
5. Removing focus indicators without providing alternatives
6. Creating custom controls without keyboard support
7. Using tables for layout instead of data
8. Generic link text like "click here" or "read more"
9. Text content embedded in images
10. Positive tabindex values that disrupt natural tab order
