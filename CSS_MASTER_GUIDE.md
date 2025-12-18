## CSS MASTER GUIDE  
*A Complete Handbook, Reference, and Real‑World Development Guide*

> This guide is written as official-style documentation. It covers core and modern CSS used in real-world production. The “complete” property reference focuses on all commonly used, standardized properties; for edge/experimental features always double‑check MDN or the specs.

---

## SECTION 1: CSS INTRODUCTION

### 1.1 What is CSS?

**CSS (Cascading Style Sheets)** is a stylesheet language used to control how HTML (and XML) documents are presented: layout, colors, typography, spacing, animations, and responsiveness.

- **HTML**: what the content is.
- **CSS**: how the content looks.
- **JavaScript**: how the page behaves.

### 1.2 Why CSS is Used

- **Separation of concerns**: Keep structure (HTML) separate from presentation (CSS).
- **Reusability**: One stylesheet can style many pages.
- **Consistency**: Uniform design system across a whole site/app.
- **Maintainability**: Centralized changes instead of inline modifications.
- **Performance**: Stylesheets are cacheable and faster than inline repetition.
- **Accessibility & UX**: Control readable typography, contrast, responsive layouts.

### 1.3 How CSS Works with HTML

Browser pipeline (simplified):

1. Parse HTML → build **DOM** tree.
2. Parse CSS → build **CSSOM** (CSS Object Model).
3. Combine DOM + CSSOM → **Render Tree**.
4. Perform layout (sizes and positions) and paint to the screen.

CSS rules target elements in the DOM using **selectors**; the **cascade** and **specificity** determine which rule “wins”.

### 1.4 Types of CSS

#### 1.4.1 Inline CSS

- **Description**: Styles declared directly on HTML elements via the `style` attribute.
- **Syntax**:

```html
<p style="color: red; font-size: 16px;">Inline styled text</p>
```

- **Pros**:
  - Quick for demos or one-off tweaks.
- **Cons**:
  - Hard to maintain, high specificity, no reuse.
- **Best practice**: Avoid in production except for very special cases (e.g. emails, dynamic style injection).

#### 1.4.2 Internal CSS

- **Description**: Styles written inside a `<style>` block in the HTML `<head>`.

```html
<head>
  <style>
    body {
      font-family: system-ui, sans-serif;
      color: #111827;
    }
    p {
      line-height: 1.6;
    }
  </style>
</head>
```

- **Pros**:
  - Good for small sites or HTML prototypes.
- **Cons**:
  - Not shared between pages, can bloat HTML.
- **Use**: Documentation pages, one-off prototypes, emails.

#### 1.4.3 External CSS

- **Description**: Separate `.css` files linked using `<link>`.

```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
```

```css
/* styles.css */
body {
  font-family: system-ui, sans-serif;
}
```

- **Pros**:
  - Reusable, cacheable, organized.
- **Best practice**: Use external stylesheets for real projects.

### 1.5 CSS Syntax

A CSS rule consists of a **selector** and a **declaration block**:

```css
selector {
  property: value;
  property-2: value-2;
}
```

- **Selector**: Targets elements (`p`, `.btn`, `#main`, etc.).
- **Properties/values**: Define styling.
- **Declaration**: `property: value;` (semicolon required except last in some minifiers).

Example:

```css
.button-primary {
  background-color: #2563eb;
  color: #ffffff;
  padding: 0.75rem 1.5rem;
  border-radius: 9999px;
}
```

### 1.6 CSS Comments

- **Syntax**:

```css
/* This is a comment */
p {
  color: #374151; /* Inline comment */
}
```

- Comments are ignored by browsers and are used for documentation, structure markers, and explanations.

### 1.7 CSS Best Practices (High-Level)

- **Use external stylesheets** and component-based organization.
- **Avoid overusing IDs** in CSS; prefer classes.
- **Keep specificity low and predictable**:
  - Prefer `.btn` over `body main section .wrapper .btn`.
- **Use modern layout systems**: Flexbox, Grid; avoid float-based layouts.
- **Use CSS Variables (custom properties)** for theme tokens.
- **Organize code** into layers/modules (e.g. reset → base → layout → components → utilities).
- **Maintain accessibility**:
  - Focus styles, contrast, prefers-reduced-motion, etc.
- **Minify** and **bundle** for production.

---

## SECTION 2: CSS HISTORY & VERSIONS

### 2.1 CSS Level 1 (CSS1)

- **Year**: 1996 (W3C Recommendation).
- **Goal**: Define basic styling for HTML.

**Major Features**:

- Fonts: `font-family`, `font-style`, `font-weight`, `font-size`.
- Text: `color`, `text-decoration`, `text-align`, `line-height`.
- Box model: `margin`, `padding`, `border`.
- Backgrounds: `background-color`, `background-image`, `background-repeat`.

**Problems Solved**:

- Removed need for inline `<font>` tags and presentational HTML.
- Introduced device-independent styling.

**Sample CSS1-style code**:

```css
body {
  font-family: "Times New Roman", serif;
  color: #333333;
  background-color: #ffffff;
}

h1 {
  font-size: 2em;
  text-align: center;
}

p {
  margin: 0.5em 0;
}
```

---

### 2.2 CSS Level 2 (CSS2)

- **Year**: 1998.
- **Novel Concepts**:
  - **Positioning**: `position: relative | absolute | fixed`.
  - **Z-index**: `z-index` stacking.
  - **Media types** and `@media` rules.
  - Advanced selectors: descendant, child, sibling.
  - Generated content: `:before`, `:after` (now `::before`, `::after`).

**Problems Solved**:

- Allowed complex page layouts without tables.
- Improved print vs. screen separation.
- Modular content styling.

**Example: Positioned elements & media rules**

```css
.banner {
  position: absolute;
  top: 20px;
  left: 20px;
  background: #111827;
  color: #f9fafb;
  padding: 1rem 2rem;
}

/* Screen vs print */
@media screen {
  body {
    font-size: 16px;
  }
}

@media print {
  body {
    font-size: 12pt;
    color: #000;
  }
}
```

---

### 2.3 CSS 2.1

- **Year**: 2011 (full Recommendation).
- **Purpose**:
  - Clarify ambiguities from CSS2.
  - Remove features without interoperable implementations.
- **Key clarifications**:
  - More precise **box model** definition.
  - Float behavior and margin-collapsing clarified.

**Example: Float and clearfix pattern**

```css
.sidebar {
  float: left;
  width: 240px;
  margin-right: 1.5rem;
}

.content {
  overflow: hidden; /* or clearfix */
}

/* clearfix utility */
.clearfix::after {
  content: "";
  display: block;
  clear: both;
}
```

---

### 2.4 CSS3 (Module-Based)

- **Concept**: CSS split into **modules**, each evolving independently (Selectors, Backgrounds & Borders, Animations, Flexbox, etc.).
- **Timeframe**: mid-2000s onwards.

**Key Modules & Features**:

- **Selectors Level 3**:
  - `:nth-child()`, `:first-child`, `:last-child`, attribute selectors.
- **Backgrounds & Borders**:
  - `border-radius`, `box-shadow`, multiple backgrounds.
- **Color**:
  - `rgba()`, `hsla()`.
- **Transforms & Animations**:
  - `transform`, `transition`, `@keyframes`, `animation`.
- **Layout**:
  - Flexbox (`display: flex`).
- **Media Queries**:
  - `@media (min-width: 768px)` etc.
- **Web Fonts**:
  - `@font-face`.

**Example: Rounded card with shadows & transitions**

```css
.card {
  background: #ffffff;
  border-radius: 0.75rem;
  box-shadow: 0 16px 40px rgba(15, 23, 42, 0.15);
  padding: 1.5rem;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 24px 60px rgba(15, 23, 42, 0.2);
}
```

---

### 2.5 “CSS4” Clarification

- There is **no single CSS4 spec**.
- The term “CSS4” is informally used to describe:
  - Newer modules and levels: Selectors Level 4, Media Queries Level 4+, Color Level 4, etc.
  - Features like `:is()`, `:where()`, `:not()`, `:has()`, container queries, new color spaces.

**Representative modern features**:

- **Selectors Level 4**: `:is()`, `:where()`, more powerful `:not()`, `:has()`.
- **Media Queries**:
  - `@media (prefers-color-scheme: dark)`.
  - `@media (prefers-reduced-motion: reduce)`.
- **Container Queries**: `@container`.
- **Subgrid**: `grid-template-rows/columns: subgrid;` (where supported).

**Example: Modern selectors & prefers-color-scheme**

```css
/* Common heading style */
:is(h1, h2, h3, h4) {
  font-family: system-ui, sans-serif;
  color: #0f172a;
}

/* Parent selector: card with image */
.card:has(img.hero) {
  border: 1px solid #3b82f6;
}

/* Dark mode via user preference */
@media (prefers-color-scheme: dark) {
  body {
    background-color: #020617;
    color: #e5e7eb;
  }
}
```

---

## SECTION 3: CSS SELECTORS (COMPLETE OVERVIEW)

### 3.1 Basic Selectors

#### 3.1.1 Universal Selector (`*`)

- **Syntax**:

```css
* {
  box-sizing: border-box;
}
```

- **Description**: Matches **all elements**.
- **Use cases**:
  - Resets (e.g. `box-sizing`).
- **Performance note**: Overuse can be slow on huge DOMs.

#### 3.1.2 Type Selector

- **Syntax**:

```css
p {
  margin-bottom: 1rem;
}
```

- **Description**: Selects elements by tag name.
- **Use cases**: Base styles for semantic elements: `body`, `h1`, `p`, `a`, `button`, etc.

#### 3.1.3 Class Selector (`.class`)

- **Syntax**:

```css
.btn-primary {
  background-color: #2563eb;
  color: #ffffff;
}
```

- **Description**: Matches any element with that class in its `class` attribute.
- **Use cases**: Components and utility classes.

#### 3.1.4 ID Selector (`#id`)

- **Syntax**:

```css
#main-content {
  max-width: 72rem;
  margin-inline: auto;
}
```

- **Description**: Matches element with exactly that `id`.
- **Specificity**: High; avoid overuse in CSS.

#### 3.1.5 Group Selector (`,`)

- **Syntax**:

```css
h1,
h2,
h3 {
  font-family: system-ui, sans-serif;
}
```

- **Description**: Combines multiple selectors for same declarations.

---

### 3.2 Combinators

#### 3.2.1 Descendant (`A B`)

```css
article p {
  color: #374151;
}
```

- Matches `p` inside `article` at any depth.

#### 3.2.2 Child (`A > B`)

```css
ul.nav > li {
  list-style: none;
}
```

- Matches direct children only.

#### 3.2.3 Adjacent Sibling (`A + B`)

```css
h2 + p {
  margin-top: 0.25rem;
}
```

- Matches the first `p` immediately after `h2`.

#### 3.2.4 General Sibling (`A ~ B`)

```css
h2 ~ p {
  color: #6b7280;
}
```

- Matches all `p` after `h2` with the same parent.

---

### 3.3 Attribute Selectors

**Patterns**:

- `[attr]`: has attribute.
- `[attr="val"]`: equals.
- `[attr^="val"]`: starts with.
- `[attr$="val"]`: ends with.
- `[attr*="val"]`: contains.
- `[attr~="word"]`: has word-separated list containing.
- `[attr|="en"]`: equals `en` or `en-...`.

**Examples**:

```css
/* Input types */
input[type="email"] {
  border-color: #3b82f6;
}

/* External links */
a[href^="http"]::after {
  content: " ↗";
  font-size: 0.8em;
}

/* PDF links */
a[href$=".pdf"] {
  color: #b91c1c;
}

/* Buttons by class pattern */
[class*="btn-"] {
  border-radius: 9999px;
}
```

---

### 3.4 Pseudo-Classes (State-Based)

Common pseudo-classes:

- Links: `:link`, `:visited`.
- Interaction: `:hover`, `:active`, `:focus`, `:focus-visible`.
- Structural: `:first-child`, `:last-child`, `:only-child`, `:nth-child(n)`, `:nth-of-type(n)`.
- Form state: `:checked`, `:disabled`, `:required`, `:valid`, `:invalid`, `:placeholder-shown`.
- Helpers: `:empty`, `:root`, `:target`, `:focus-within`.

**Examples**:

```css
a {
  color: #2563eb;
}

/* Hover & focus (accessibility) */
a:hover,
a:focus-visible {
  text-decoration: underline;
}

/* Zebra table rows */
tbody tr:nth-child(odd) {
  background: #f9fafb;
}

/* Highlight invalid input */
input:invalid {
  border-color: #dc2626;
}
```

---

### 3.5 Pseudo-Elements (Sub-Parts)

- `::before`, `::after`
- `::first-line`, `::first-letter`
- `::selection`
- `::marker` (list markers)
- `::placeholder` (form placeholders)

**Example: Badge icon via `::before`**

```css
.button-icon::before {
  content: "🔍";
  margin-right: 0.5rem;
}
```

**Example: Custom placeholder**

```css
input::placeholder {
  color: #9ca3af;
  font-style: italic;
}
```

---

### 3.6 Advanced Selector Functions

#### 3.6.1 `:is()`

- **Purpose**: Group selector lists with better specificity handling.
- **Syntax**:

```css
:is(h1, h2, h3) {
  font-weight: 700;
}
```

- **Use**: Reduces repetition in large selector lists.

#### 3.6.2 `:where()`

- **Purpose**: Same as `:is()` but **zero specificity**.
- **Syntax**:

```css
:where(article, section, aside) > h2 {
  margin-top: 2rem;
}
```

- **Use**: Low-priority structural styles that are easy to override.

#### 3.6.3 `:not()`

- **Purpose**: Exclude elements.
- **Syntax**:

```css
button:not(.btn-primary) {
  background: #e5e7eb;
}
```

- **Use**: Style all but certain subsets.

#### 3.6.4 `:has()`

- **Purpose**: Parent/ancestor-level selection based on descendants.
- **Support**: Modern browsers; check MDN before critical usage.

```css
/* Card with badge */
.card:has(.badge) {
  border-color: #10b981;
}

/* Form group with invalid input */
.form-group:has(input:invalid) {
  border-left: 3px solid #dc2626;
  padding-left: 0.75rem;
}
```

---

## SECTION 4: CSS BOX MODEL

### 4.1 Conceptual Layers

From inner to outer:

1. **Content box**: text, images.
2. **Padding**: inside border.
3. **Border**: line around box.
4. **Margin**: outside border, separating from other elements.

### 4.2 Content Size: `width`, `height`, min/max variants

- **Properties**:
  - `width`, `height`
  - `min-width`, `max-width`, `min-height`, `max-height`
- **Common values**: length (`px`, `rem`), `%`, `auto`, `fit-content`, `min-content`, `max-content`.

```css
.article {
  max-width: 65ch; /* ideal measure for text */
  margin-inline: auto;
}

.image {
  width: 100%;
  max-width: 400px;
}
```

---

### 4.3 `padding` (Inner Spacing)

- **Syntax**:

```css
/* all sides */
padding: 16px;

/* top | right | bottom | left */
padding: 8px 12px 16px 20px;
```

- **Default**: `0`.
- **Use**: Space inside a box; often for buttons, cards, sections.

---

### 4.4 `border` (Visual Edges)

- **Shorthand**:

```css
border: 1px solid #e5e7eb;
```

- **Sub-properties**:
  - `border-width`
  - `border-style`
  - `border-color`
  - `border-radius` (corner rounding)
- **Common uses**: Card outlines, separators, input fields.

---

### 4.5 `margin` (Outer Spacing)

- **Syntax**:

```css
/* vertical | horizontal */
margin: 1rem auto;
/* top | right | bottom | left */
margin: 1rem 0 1.5rem 0;
```

- **Use**:
  - Stack layout spacing.
  - Center blocks with `margin-inline: auto` and fixed/limited width.

**Margin collapsing**: Adjacent vertical margins of blocks may combine. To avoid unexpected collapse, you can:

- Add `padding` or `border`.
- Use `overflow: auto` or `display: flow-root`.

```css
.section {
  padding-block: 2rem;
  border-top: 1px solid #e5e7eb;
}
```

---

### 4.6 `box-sizing`

- **Values**:
  - `content-box` (default).
  - `border-box`.

**Best practice**:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

- Makes `width` and `height` include padding and border → easier layout math.

---

### 4.7 `overflow`

- **Controls** content exceeding an element’s box.
- **Values**:
  - `visible` (default): overflow is visible.
  - `hidden`: clipped, no scroll.
  - `scroll`: always scrollbars.
  - `auto`: scrollbars if needed.

```css
.code-block {
  max-height: 320px;
  overflow: auto;
}
```

---

## SECTION 5: CSS LAYOUT SYSTEMS

### 5.1 Normal Flow

- Block elements stack vertically.
- Inline elements flow horizontally and wrap.
- Most layout starts from normal flow, then enhanced by Flexbox/Grid.

```css
p {
  margin-bottom: 1rem;
}
```

---

### 5.2 `display` Property (Core Types)

#### 5.2.1 `display: block`

```css
div,
p,
section {
  display: block; /* default for these elements */
}
```

- Takes full width; starts on a new line.

#### 5.2.2 `display: inline`

```css
span {
  display: inline; /* default for span */
}
```

- No line break; width/height ignored; used for text fragments.

#### 5.2.3 `display: inline-block`

```css
.badge {
  display: inline-block;
  padding: 0.25rem 0.5rem;
}
```

- Inline flow but can have width/height and box properties.

#### 5.2.4 `display: none`

```css
.modal {
  display: none;
}

.modal--open {
  display: flex;
}
```

- Element not rendered; removed from layout.

> Modern display values also include `flex`, `grid`, `inline-flex`, `inline-grid`, `contents`, `flow-root`.

---

### 5.3 Positioning (Detailed)

#### 5.3.1 `position: static` (default)

```css
.element {
  position: static;
}
```

- Part of normal flow; `top/right/bottom/left` ignored.

#### 5.3.2 `position: relative`

```css
.card {
  position: relative;
  top: -4px; /* visual offset */
}
```

- Still in flow (space reserved), but visually offset.
- Creates a containing block for absolutely positioned children.

#### 5.3.3 `position: absolute`

```css
.tooltip-wrapper {
  position: relative;
}

.tooltip {
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
}
```

- Removed from flow; positioned relative to closest positioned ancestor (or viewport if none).

#### 5.3.4 `position: fixed`

```css
.floating-button {
  position: fixed;
  right: 1.5rem;
  bottom: 1.5rem;
}
```

- Relative to viewport, unaffected by scrolling.

#### 5.3.5 `position: sticky`

```css
.table-header {
  position: sticky;
  top: 0;
  background-color: #f9fafb;
  z-index: 2;
}
```

- Acts as `relative` until scroll threshold, then sticks like `fixed`.

---

### 5.4 Float & Clear

> Legacy; useful for text wrap; avoid for main layout.

#### 5.4.1 `float`

```css
.article img.figure {
  float: left;
  margin: 0 1rem 1rem 0;
}
```

- Takes element out of normal flow; text wraps around.

#### 5.4.2 `clear`

```css
.footer {
  clear: both;
}
```

- Prevents the element from sitting next to floated elements on specified side.

---

### 5.5 Flexbox – Full Guide

#### 5.5.1 Basic Flex Container

```css
.flex {
  display: flex;
}
```

#### 5.5.2 Main Axis vs Cross Axis

- `flex-direction: row` (default): main axis horizontal.
- `flex-direction: column`: main axis vertical.

#### 5.5.3 Container Properties

- **`flex-direction`**:

```css
.flex-row {
  display: flex;
  flex-direction: row;
}

.flex-col {
  display: flex;
  flex-direction: column;
}
```

- **`flex-wrap`**:

```css
.flex-wrap {
  display: flex;
  flex-wrap: wrap;
}
```

- **`flex-flow`**:

```css
.flex-flow {
  display: flex;
  flex-flow: row wrap;
}
```

- **`justify-content`** (main axis alignment):

```css
.flex-center {
  justify-content: center;
}

.flex-space-between {
  justify-content: space-between;
}
```

- **`align-items`** (cross axis alignment):

```css
.flex-align-center {
  align-items: center;
}
```

- **`align-content`** (multiple rows):

```css
.flex-multi-row {
  flex-wrap: wrap;
  align-content: space-between;
}
```

- **`gap`** (since Flexbox supports `gap`):

```css
.flex-gap {
  display: flex;
  gap: 1rem;
}
```

#### 5.5.4 Item Properties

- **`flex-grow`**:

```css
.item-grow {
  flex-grow: 1;
}
```

- **`flex-shrink`**:

```css
.item-no-shrink {
  flex-shrink: 0;
}
```

- **`flex-basis`**:

```css
.item-basis {
  flex-basis: 200px;
}
```

- **`flex` shorthand**: `flex: grow shrink basis`.

```css
.item {
  flex: 1 1 0; /* fill available space evenly */
}

.item-fixed {
  flex: 0 0 240px; /* fixed width/height */
}
```

- **`align-self`**:

```css
.item-top {
  align-self: flex-start;
}
```

- **`order`**:

```css
.nav-item--cta {
  order: 1;
}
```

#### 5.5.5 Real Flex Layout – Responsive Cards

```html
<section class="card-grid">
  <article class="card">...</article>
  <article class="card">...</article>
  <article class="card">...</article>
</section>
```

```css
.card-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
}

.card {
  flex: 1 1 280px;
  max-width: 360px;
}
```

---

### 5.6 CSS Grid – Full Guide

#### 5.6.1 Basic Grid Container

```css
.grid {
  display: grid;
  gap: 1rem;
}
```

#### 5.6.2 Defining Tracks

- **`grid-template-columns` / `grid-template-rows`**:

```css
.grid-3-cols {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

.grid-responsive {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
}
```

#### 5.6.3 Areas

```css
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
}

.header {
  grid-area: header;
}
.sidebar {
  grid-area: sidebar;
}
.main {
  grid-area: main;
}
.footer {
  grid-area: footer;
}
```

#### 5.6.4 Grid Item Placement

```css
.item-span-two {
  grid-column: 1 / 3; /* span first two columns */
  grid-row: 1 / 2;
}
```

- Shorthand `grid-area: row-start / col-start / row-end / col-end;`.

---

### 5.7 Multi-Column Layout

- **Properties**:
  - `columns`, `column-count`, `column-width`.
  - `column-gap`, `column-rule`.
  - `column-span`.

```css
.article {
  column-count: 2;
  column-gap: 2rem;
}

/* Headings span full width */
.article h2 {
  column-span: all;
}
```

- Use for text-heavy content, magazines, newspaper-like layouts.

---

## SECTION 6: SECTION DIVISION & PAGE STRUCTURE

HTML5 semantic elements + CSS layout.

### 6.1 Common Structural Elements

- `header` – top of page or section.
- `nav` – group of navigation links.
- `main` – main content (one per page).
- `section` – thematic grouping of content.
- `article` – self-contained composition.
- `aside` – sidebar or tangential content.
- `footer` – bottom of page or section.

### 6.2 Layout with Flexbox Example

```html
<body>
  <header class="site-header">Header</header>
  <div class="layout">
    <aside class="sidebar">Sidebar</aside>
    <main class="main-content">
      <section>Section 1</section>
      <section>Section 2</section>
    </main>
  </div>
  <footer class="site-footer">Footer</footer>
</body>
```

```css
body {
  margin: 0;
  font-family: system-ui, sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.site-header,
.site-footer {
  padding: 1rem 2rem;
  background-color: #111827;
  color: #f9fafb;
}

.layout {
  display: flex;
  flex: 1;
  min-height: 0;
}

.sidebar {
  width: 260px;
  background: #0b1120;
  color: #e5e7eb;
  padding: 1.5rem 1rem;
}

.main-content {
  flex: 1;
  padding: 2rem;
}
```

### 6.3 Layout with Grid Example

```css
.page {
  display: grid;
  min-height: 100vh;
  grid-template-rows: auto 1fr auto;
}

.page__main {
  display: grid;
  grid-template-columns: 260px minmax(0, 1fr);
}

.sidebar {
  background: #020617;
}
```

---

## SECTION 7: CARD DESIGN IN CSS

### 7.1 Card Layout Structure

```html
<article class="card">
  <img src="image.jpg" alt="" class="card__image" />
  <div class="card__body">
    <h3 class="card__title">Card title</h3>
    <p class="card__text">Short description...</p>
    <button class="card__button">Learn more</button>
  </div>
</article>
```

### 7.2 Base Card Styles

```css
.card {
  background-color: #ffffff;
  border-radius: 1rem;
  overflow: hidden;
  box-shadow: 0 18px 40px rgba(15, 23, 42, 0.18);
  display: flex;
  flex-direction: column;
  transition: transform 0.18s ease, box-shadow 0.18s ease;
}

.card__image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.card__body {
  padding: 1.25rem 1.5rem 1.5rem;
}

.card__title {
  font-size: 1.1rem;
  margin-bottom: 0.5rem;
}

.card__text {
  margin-bottom: 1rem;
  color: #6b7280;
}
```

### 7.3 Shadows & Hover Effects

```css
.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 28px 80px rgba(15, 23, 42, 0.25);
}

.card__button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.6rem 1.3rem;
  border-radius: 9999px;
  border: none;
  background: linear-gradient(135deg, #3b82f6, #2563eb);
  color: #ffffff;
  cursor: pointer;
  font-weight: 500;
  transition: background 0.15s ease, transform 0.15s ease;
}

.card__button:hover {
  transform: translateY(-1px);
}
```

### 7.4 Responsive Card Grid

```css
.card-grid {
  display: grid;
  gap: 1.5rem;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
}
```

---

## SECTION 8: TABLE DESIGN IN CSS

### 8.1 Basic Table Structure

```html
<table class="table">
  <caption>Monthly Sales</caption>
  <thead>
    <tr>
      <th>Month</th>
      <th>Sales</th>
      <th>Growth</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>January</td>
      <td>$20,000</td>
      <td>+5%</td>
    </tr>
    <!-- ... -->
  </tbody>
</table>
```

### 8.2 Key Properties

#### 8.2.1 `table-layout`

- `auto` (default): Column widths based on content.
- `fixed`: Faster layout; widths based on table width and first row.

```css
.table {
  width: 100%;
  border-collapse: collapse;
  table-layout: fixed;
}
```

#### 8.2.2 `border-collapse`

- `separate` (default).
- `collapse`: adjacent cell borders merged.

```css
.table {
  border-collapse: collapse;
}
```

#### 8.2.3 `caption-side`

```css
.table caption {
  caption-side: top;
  font-weight: 600;
  margin-bottom: 0.75rem;
}
```

#### 8.2.4 `nth-child` styling

```css
.table tbody tr:nth-child(odd) {
  background: #f9fafb;
}

.table tbody tr:hover {
  background: #eff6ff;
}
```

### 8.3 Responsive & Scrollable Tables

```css
.table-wrapper {
  max-width: 100%;
  overflow-x: auto;
}

.table {
  min-width: 600px;
}
```

---

## SECTION 9: TYPOGRAPHY & TEXT PROPERTIES

### 9.1 `font-family`

```css
body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}
```

### 9.2 `font-size`

- Use relative units (`rem`) for scalability.

```css
html {
  font-size: 16px;
}

body {
  font-size: 1rem; /* 16px */
}

.small {
  font-size: 0.875rem;
}
```

### 9.3 `font-weight`

```css
h1 {
  font-weight: 700;
}

p {
  font-weight: 400;
}
```

### 9.4 `font-style`

```css
.emphasis {
  font-style: italic;
}
```

### 9.5 `line-height`

```css
body {
  line-height: 1.6;
}
```

### 9.6 `letter-spacing` & `word-spacing`

```css
.tracking-tight {
  letter-spacing: -0.02em;
}

.tracking-wide {
  letter-spacing: 0.1em;
}
```

### 9.7 `text-align`

```css
.text-center {
  text-align: center;
}
```

### 9.8 `text-decoration`

```css
.link {
  text-decoration: underline;
  text-decoration-thickness: 2px;
  text-underline-offset: 2px;
}
```

### 9.9 `text-transform`

```css
.uppercase {
  text-transform: uppercase;
}
```

### 9.10 `white-space`

```css
.nowrap {
  white-space: nowrap;
}

.preformatted {
  white-space: pre-wrap;
}
```

### 9.11 `text-overflow`

```css
.ellipsis {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

---

## SECTION 10: COLORS, BACKGROUNDS & VISUALS

### 10.1 Color Formats

- **HEX**: `#1f2937`.
- **RGB**: `rgb(31, 41, 55)`.
- **RGBA**: `rgba(31, 41, 55, 0.5)`.
- **HSL**: `hsl(220 16% 22%)`.

```css
.primary-text {
  color: #111827;
}
```

### 10.2 `background-color` & `background-image`

```css
.hero {
  background-color: #0f172a;
  background-image: url("bg-pattern.svg");
}
```

### 10.3 Gradients

```css
.button-gradient {
  background-image: linear-gradient(135deg, #6366f1, #ec4899);
}
```

### 10.4 `background-size`, `background-position`, `background-repeat`

```css
.hero {
  background-image: url("bg-hero.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
```

### 10.5 `opacity`

```css
.overlay {
  background-color: #000000;
  opacity: 0.6;
}
```

> Better: use `rgba()` for background so child elements don’t inherit reduced opacity.

---

## SECTION 11: EFFECTS & ANIMATIONS

### 11.1 `transition`

```css
.button {
  transition: background-color 0.15s ease, transform 0.15s ease;
}
```

### 11.2 `transform`

```css
.card:hover {
  transform: translateY(-4px) scale(1.01);
}
```

### 11.3 `animation` & `@keyframes`

```css
@keyframes pulse {
  0%,
  100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

.pulse-button {
  animation: pulse 1.5s ease-in-out infinite;
}
```

### 11.4 `filter`

```css
.image-muted {
  filter: grayscale(100%) blur(2px);
}
```

### 11.5 Shadows: `box-shadow`, `text-shadow`

```css
.card {
  box-shadow: 0 16px 40px rgba(15, 23, 42, 0.2);
}

.text-glow {
  text-shadow: 0 0 12px rgba(56, 189, 248, 0.8);
}
```

---

## SECTION 12: MEDIA QUERIES & RESPONSIVE DESIGN

### 12.1 Basic Syntax

```css
@media (min-width: 768px) {
  .layout {
    display: grid;
    grid-template-columns: 260px 1fr;
  }
}
```

### 12.2 `min-width` / `max-width`

- **Mobile-first**: define base for small screens, add `min-width` breakpoints.

```css
.container {
  padding-inline: 1rem;
}

@media (min-width: 768px) {
  .container {
    padding-inline: 2rem;
  }
}
```

### 12.3 Orientation & Device Queries

```css
@media (orientation: landscape) {
  .gallery {
    grid-auto-flow: column;
  }
}
```

### 12.4 Responsive Typography (using `clamp()`)

```css
.h1 {
  font-size: clamp(1.875rem, 1.2rem + 1.5vw, 2.75rem);
}
```

### 12.5 Breakpoint Strategy (Example)

- `sm`: 640px
- `md`: 768px
- `lg`: 1024px
- `xl`: 1280px

```css
@media (min-width: 640px) { /* sm */ }
@media (min-width: 768px) { /* md */ }
@media (min-width: 1024px) { /* lg */ }
@media (min-width: 1280px) { /* xl */ }
```

---

## SECTION 13: MODERN CSS FEATURES

### 13.1 CSS Variables (Custom Properties)

```css
:root {
  --color-primary: #3b82f6;
  --radius-lg: 1rem;
}

.button {
  background-color: var(--color-primary);
  border-radius: var(--radius-lg);
}
```

### 13.2 `calc()`

```css
.sidebar {
  width: calc(100% - 3rem);
}
```

### 13.3 `clamp()`

```css
.title {
  font-size: clamp(1.5rem, 1.1rem + 1vw, 2.25rem);
}
```

### 13.4 `aspect-ratio`

```css
.card__media {
  aspect-ratio: 16 / 9;
}
```

### 13.5 Container Queries

```css
.card-grid {
  container-type: inline-size;
}

.card {
  padding: 1rem;
}

@container (min-width: 480px) {
  .card {
    display: grid;
    grid-template-columns: 1fr 2fr;
  }
}
```

### 13.6 Logical Properties

```css
.section {
  padding-block: 2rem;
  padding-inline: 1.5rem;
}
```

### 13.7 `prefers-color-scheme`

```css
@media (prefers-color-scheme: dark) {
  body {
    background-color: #020617;
    color: #e5e7eb;
  }
}
```

---

## SECTION 14: CSS PROPERTY REFERENCE (A–Z OVERVIEW)

Below is a compact, practical “encyclopedia style” list of **commonly used** properties grouped by category, with syntax and examples. (For every niche/experimental property, consult MDN.)

### 14.1 Layout & Box Model

- **`display`**: `block | inline | flex | grid | inline-block | none | contents | flow-root | ...`

```css
.element {
  display: flex;
}
```

- **`position`**: `static | relative | absolute | fixed | sticky`.

```css
.element {
  position: relative;
}
```

- **`top/right/bottom/left/inset`**: offsets for positioned elements.

```css
.tooltip {
  position: absolute;
  top: 100%;
  left: 0;
}
```

- **`z-index`**: stacking order (integer; works on positioned elements).

```css
.modal {
  position: fixed;
  z-index: 1000;
}
```

- **`float`**: `left | right | inline-start | inline-end | none`.
- **`clear`**: `left | right | both | none`.

- **`box-sizing`**: `content-box | border-box`.
- **`width/height/min-/max-`**: size constraints.
- **`margin/margin-*`**: outer spacing.
- **`padding/padding-*`**: inner spacing.
- **`border/border-*`**: border width, style, color.
- **`border-radius`**: rounded corners.

```css
.box {
  border-radius: 0.75rem;
}
```

- **`overflow/overflow-x/overflow-y`**: `visible | hidden | scroll | auto | clip`.

---

### 14.2 Flexbox & Grid

- **Flex container**:
  - `display: flex | inline-flex;`
  - `flex-direction`
  - `flex-wrap`
  - `flex-flow`
  - `justify-content`
  - `align-items`
  - `align-content`
  - `gap`, `row-gap`, `column-gap`

- **Flex items**:
  - `flex-grow`, `flex-shrink`, `flex-basis`, `flex`
  - `align-self`
  - `order`

- **Grid container**:
  - `display: grid | inline-grid;`
  - `grid-template-rows`, `grid-template-columns`
  - `grid-template-areas`
  - `grid-auto-rows`, `grid-auto-columns`, `grid-auto-flow`
  - `justify-items`, `align-items`
  - `justify-content`, `align-content`
  - `gap`

- **Grid items**:
  - `grid-row`, `grid-row-start`, `grid-row-end`
  - `grid-column`, `grid-column-start`, `grid-column-end`
  - `grid-area`

---

### 14.3 Typography

- **`font-family`**
- **`font-size`**
- **`font-weight`**
- **`font-style`**
- **`font-variant`** (e.g. `small-caps`).
- **`font-stretch`**.
- **`font`** (shorthand).

```css
body {
  font: 400 1rem/1.6 system-ui, sans-serif;
}
```

- **`line-height`**
- **`letter-spacing`**
- **`word-spacing`**
- **`text-align`**: `left | right | center | justify | start | end`.
- **`text-decoration`**
- **`text-transform`**: `none | uppercase | lowercase | capitalize`.
- **`text-indent`**
- **`text-overflow`**
- **`white-space`**
- **`direction`** (for RTL languages).
- **`text-shadow`**

---

### 14.4 Color & Background

- **`color`**
- **`background-color`**
- **`background-image`**
- **`background-size`**: `cover | contain | <length>`.
- **`background-position`**.
- **`background-repeat`**.
- **`background-attachment`**.
- **`background-clip`**
- **`background-origin`**
- **`background`** (shorthand).

```css
.hero {
  background: linear-gradient(135deg, #0f172a, #1e293b);
}
```

---

### 14.5 Borders & Outline

- **`border`**, `border-top/right/bottom/left`.
- **`border-style`**, `border-width`, `border-color`.
- **`border-radius`**
- **`border-image`**
- **`outline`, `outline-color`, `outline-style`, `outline-width`, `outline-offset`**.

```css
.button:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

---

### 14.6 Effects & Transforms

- **`opacity`**
- **`box-shadow`**
- **`text-shadow`**
- **`filter`**
- **`transform`**, `transform-origin`, `transform-style`.
- **`backface-visibility`**
- **`perspective`**

---

### 14.7 Animations & Transitions

- **Transitions**:
  - `transition-property`
  - `transition-duration`
  - `transition-timing-function`
  - `transition-delay`
  - `transition` shorthand.

- **Animations**:
  - `@keyframes`
  - `animation-name`
  - `animation-duration`
  - `animation-timing-function`
  - `animation-delay`
  - `animation-iteration-count`
  - `animation-direction`
  - `animation-fill-mode`
  - `animation-play-state`
  - `animation` shorthand.

---

### 14.8 Lists & Tables

- **Lists**:
  - `list-style-type`
  - `list-style-position`
  - `list-style-image`
  - `list-style` shorthand.

- **Tables**:
  - `border-collapse`
  - `border-spacing`
  - `table-layout`
  - `caption-side`
  - `empty-cells`

---

### 14.9 Misc & UI

- **`cursor`**
- **`user-select`**
- **`resize`**
- **`caret-color`**
- **`appearance`** (browser-dependent).
- **`scroll-behavior`**
- **`scroll-snap-type`**, `scroll-snap-align`
- **`will-change`** (performance hint).

---

### 14.10 Custom Properties & Functions

- **Custom Props**: `--name`, `var(--name, fallback)`.
- **Functions**:
  - `calc()`, `min()`, `max()`, `clamp()`.
  - `url()`, `var()`, color functions (`rgb`, `hsl`, etc.).

---

## SECTION 15: PERFORMANCE, BEST PRACTICES & COMMON MISTAKES

### 15.1 CSS Optimization Tips

- **Minify & bundle** CSS for production.
- **Avoid deep selectors** like `body main .page .sidebar ul li a`.
- **Reuse classes** and utilities, avoid duplication.
- **Use `will-change` sparingly** for animations.
- Prefer `transform` and `opacity` for animations (GPU-friendly).

### 15.2 Maintainable CSS Architecture

- Consider:
  - **BEM** (Block–Element–Modifier).
  - **ITCSS**, **SMACSS**, or component-based organization.
- Separate:
  - **Base** (resets, typography).
  - **Layout** (grid, flex containers).
  - **Components** (cards, buttons).
  - **Utilities** (margin helpers, display helpers).

### 15.3 BEM Naming Example

```css
.card {}
.card__title {}
.card__button {}
.card--featured {}
```

### 15.4 Common Mistakes

- Overusing IDs for styling.
- Excessive `!important`.
- Not accounting for responsive behavior.
- Using fixed pixel sizes everywhere (vs `rem`, `%`).
- Removing focus outlines without providing an accessible alternative.

### 15.5 Accessibility Considerations

- Ensure color contrast meets WCAG.
- Preserve keyboard focus styles.
- Respect `prefers-reduced-motion`.
- Use semantic HTML + CSS (don’t fake checkboxes without ARIA).
- Avoid text in images when possible.

---

*End of CSS Master Guide.*


