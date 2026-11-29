
# Assignment 2.9 – HTML Accessibility Repair

## 1. Introduction

This assignment focuses on identifying inaccessible HTML markup and replacing it with native semantic HTML elements.

The goal is to improve accessibility for keyboard users, screen-reader users and other people interacting with web pages.

## 2. Original and Repaired Markup

### A. Login Button

**Original code:**
```html
<div onclick="login()">Login</div>
```

**Problem:**
A div is not naturally keyboard-accessible and does not communicate button functionality to screen readers.

**Repaired code:**
```html
<button type="button">Login</button>
```

**Why the repair is better:**
A native button can receive keyboard focus and be activated using Enter or Space. Screen readers also recognize it as a button.

### B. Page Heading

**Original code:**
```html
<div class="heading">About Us</div>
```

**Problem:**
A div does not provide heading semantics or contribute to the document's heading hierarchy.

**Repaired code:**
```html
<h1>About Us</h1>
```

**Why the repair is better:**
The h1 identifies the main heading of the page. Screen-reader users can navigate headings to understand the page structure more easily.

### C. Image Alternative Text

**Original code:**
```html
<img src="team.jpg">
```

**Problem:**
The image has no alternative text. Screen-reader users may not understand what the image communicates.

**Repaired code:**
```html
<img src="team.jpg" alt="Members of the development team standing together.">
```

**Why the repair is better:**
The alt attribute provides a text description of the meaningful image. If an image is purely decorative, an empty alt attribute (alt="") should be used instead.

### D. Form Label

**Original code:**
```html
<div>
    Name
    <input type="text">
</div>
```

**Problem:**
The text Name is not programmatically associated with the input field.

**Repaired code:**
```html
<label for="name">Name:</label>
<input type="text" id="name" name="name">
```

**Why the repair is better:**
The label is connected to the input through the matching for and id attributes. Screen readers can announce the field's purpose, and clicking the label focuses the input.

### E. Meaningful Link Text

**Original code:**
```html
<a href="/services">Click here</a>
```

**Problem:**
Click here does not explain where the link leads.

**Repaired code:**
```html
<a href="/services">Services page</a>
```

**Why the repair is better:**
The link text describes its destination. Screen-reader users and other visitors can understand the link's purpose without needing additional context.

## 3. Document Language

The repaired HTML document includes:

```html
<html lang="en">
```

This identifies English as the document's language. It helps screen readers use appropriate pronunciation rules and improves accessibility for users.

## 4. Native HTML and Keyboard Accessibility

Native HTML elements such as buttons, links, headings and form controls provide built-in browser accessibility features.

Using a generic div to imitate a button would require additional work to reproduce keyboard interaction and accessibility semantics.

Using native elements makes the page easier to navigate and understand without unnecessary JavaScript.

## 5. MDN HTML Accessibility Exercises – Reflection

From completing the MDN HTML accessibility exercises, I learned that using the correct HTML element is important beyond how a webpage looks.

First, I learned that native HTML elements such as buttons and headings provide meaning and built-in accessibility features that generic div elements do not provide.

Second, I learned that form inputs should have properly associated labels so users relying on screen readers can understand what information each field requires.

Third, I learned that links should have meaningful text that describes their destinations instead of using vague phrases such as Click here.

I also learned that images need appropriate alternative text when they communicate meaningful information, while decorative images should use empty alt text.

Overall, I now understand that accessibility should be considered when writing HTML, not added as an afterthought.

## 6. Project Files

- `index.html` – Complete repaired HTML accessibility document.
- `team.jpg` – Image used in the repaired document.

## 7. Validation

The HTML document was checked using the W3C HTML Validator.

**Validation result:** [Enter your actual validation result here.]

## 8. Project Link

GitHub Repository: [Paste your public GitHub repository link here]
