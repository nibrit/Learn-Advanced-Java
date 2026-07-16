# 📘 Complete HTML Study Notes

> A topic-by-topic reference covering HTML from fundamentals to HTML5, with code examples, tables, and diagrams (Mermaid diagrams render natively on GitHub).

---

## Table of Contents

1. [Introduction to HTML](#1-introduction-to-html)
2. [HTML Document Structure](#2-html-document-structure)
3. [HTML Tags](#3-html-tags)
4. [HTML Elements](#4-html-elements)
5. [HTML Attributes](#5-html-attributes)
6. [Headings and Paragraphs](#6-html-headings-and-paragraphs)
7. [Text Formatting Tags](#7-html-text-formatting-tags)
8. [Semantic Tags](#8-html-semantic-tags)
9. [Lists](#9-lists-in-html)
10. [Anchor Tag & Hyperlinks](#10-anchor-tag-and-hyperlinks)
11. [Image Tag](#11-image-tag)
12. [Tables](#12-html-tables)
13. [Forms](#13-html-forms)
14. [Form Elements](#14-html-form-elements)
15. [Form Input Attributes](#15-form-input-attributes)
16. [Multimedia](#16-html-multimedia)
17. [Marquee (Obsolete)](#17-marquee-tag)
18. [Comments](#18-html-comments)
19. [Special Characters & Entities](#19-html-special-characters-and-entities)
20. [IDs and Classes](#20-html-ids-and-classes)
21. [Containers](#21-html-containers)
22. [HTML5 Interactive Elements](#22-html5-interactive-elements)
23. [Best Practices](#23-html-best-practices)
24. [Deprecated & Obsolete Tags](#24-deprecated-and-obsolete-html-tags)

---

## 1. Introduction to HTML

### 1.1 HTML Basics

**What is HTML?**
HTML (**HyperText Markup Language**) is the standard *markup language* used to create the structure and content of web pages. It is not a programming language — it has no logic, loops, or variables. It simply describes **what** content is (a heading, a paragraph, a link) using tags.

- **Hyper**Text → text containing links to other text (hypertext)
- **Markup** → tags that "mark up" content to give it meaning
- **Language** → a set of rules/syntax browsers understand

**Purpose of HTML**
- Structures content (headings, paragraphs, lists, tables)
- Embeds media (images, audio, video)
- Creates hyperlinks between pages
- Provides the skeleton that CSS styles and JavaScript makes interactive

**HTML vs CSS vs JavaScript**

| Technology | Role | Analogy |
|---|---|---|
| HTML | Structure/content | Skeleton of a body |
| CSS | Presentation/styling | Skin, clothes, appearance |
| JavaScript | Behavior/interactivity | Muscles/nervous system (movement) |

```html
<!-- HTML: structure -->
<button class="btn">Click me</button>

<!-- CSS: presentation -->
<style>
  .btn { background: #4f46e5; color: white; padding: 10px 20px; border-radius: 8px; }
</style>

<!-- JavaScript: behavior -->
<script>
  document.querySelector('.btn').addEventListener('click', () => alert('Clicked!'));
</script>
```

**How HTML Works / How Browsers Interpret HTML**

```mermaid
flowchart LR
    A[.html file] --> B[Browser requests file]
    B --> C[HTML Parser reads tags top to bottom]
    C --> D[Builds DOM Document Object Model]
    D --> E[CSS applied -> CSSOM]
    E --> F[JS executed]
    F --> G[Render Tree]
    G --> H[Page painted on screen]
```

The browser reads HTML **top to bottom**, converts tags into a tree-like structure called the **DOM (Document Object Model)**, then combines it with CSS (CSSOM) to paint pixels on the screen.

**HTML File Extensions**
- `.html` — modern, most common
- `.htm` — legacy (3-letter extension era of old OSes like DOS); functionally identical today

**Creating Your First HTML File**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
    <p>This is my first HTML page.</p>
</body>
</html>
```

**Running an HTML File in a Browser**
1. Save the file as `index.html`
2. Double-click it, or right-click → "Open with" → any browser
3. For live-reload while coding, use VS Code's **Live Server** extension

---

### 1.2 HTML Versions

| Version | Year | Key Notes |
|---|---|---|
| HTML | 1993 | Tim Berners-Lee's original proposal, very limited tags |
| HTML 2.0 | 1995 | First standardized specification (IETF) |
| HTML 3.2 | 1997 | Added tables, applets, text flow around images |
| HTML 4.01 | 1999 | Introduced CSS support, scripting, stricter structure |
| XHTML | 2000 | HTML rewritten as strict XML (all tags must close, lowercase, quoted attributes) |
| HTML5 | 2014 (W3C Rec) | Native audio/video, semantic tags, canvas, forms API, mobile-friendly — current standard |

---

### 1.3 Basic HTML Terminology

```html
<p class="intro">Hello World</p>
```

| Term | Meaning | In example |
|---|---|---|
| **Tag** | Keyword in angle brackets that defines an element | `<p>`, `</p>` |
| **Element** | The tag + its content (+ attributes) together | `<p class="intro">Hello World</p>` |
| **Attribute** | Extra info added inside opening tag | `class` |
| **Attribute Value** | Value assigned to an attribute | `"intro"` |
| **Content** | The information between opening/closing tags | `Hello World` |
| **Opening Tag** | Marks start of element | `<p>` |
| **Closing Tag** | Marks end of element | `</p>` |
| **Empty/Void Element** | Has no closing tag/content | `<br>`, `<img>` |
| **Parent Element** | Element containing another | `<div>` around `<p>` |
| **Child Element** | Element nested inside another | `<p>` inside `<div>` |
| **Sibling Elements** | Elements sharing the same parent | Two `<p>` inside same `<div>` |
| **Nested Elements** | Elements placed inside other elements | `<ul><li>...</li></ul>` |

```html
<div>                <!-- Parent -->
  <p>First</p>        <!-- Child / Sibling of second <p> -->
  <p>Second</p>        <!-- Child / Sibling of first <p> -->
</div>
```

---

## 2. HTML Document Structure

### 2.1 Basic HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Page Title</title>
</head>
<body>
    <!-- Visible content goes here -->
</body>
</html>
```

```mermaid
graph TD
    A["&lt;!DOCTYPE html&gt;"] --> B["&lt;html&gt;"]
    B --> C["&lt;head&gt;"]
    B --> D["&lt;body&gt;"]
    C --> C1["&lt;title&gt;"]
    C --> C2["&lt;meta&gt;"]
    C --> C3["&lt;link&gt;"]
    C --> C4["&lt;style&gt;"]
    C --> C5["&lt;script&gt;"]
    D --> D1["Headings, text, images, links, forms..."]
```

- **`<!DOCTYPE html>`** — Not a tag; it's a declaration telling the browser to render in **standards mode** (HTML5). Must be the very first line.
- **`<html>`** — The root element wrapping the entire page.
- **`<head>`** — Metadata container; nothing here is directly visible on the page.
- **`<body>`** — Contains everything the user actually sees.

### 2.2 `<html>` Element

```html
<html lang="en">
```
- **Purpose**: Root element; everything else nests inside it.
- **`lang` attribute**: Declares the page's language (`en`, `ta`, `de`, `es`...). Improves accessibility (screen readers), SEO, and enables correct spell-check/translation.

### 2.3 `<head>` Element

| Tag | Purpose |
|---|---|
| `<title>` | Text shown in browser tab / search results |
| `<meta>` | Metadata: charset, viewport, description, etc. |
| `<link>` | Links external resources (mainly CSS, favicons) |
| `<style>` | Internal/embedded CSS |
| `<script>` | JavaScript (can also go before `</body>`) |
| `<base>` | Sets a base URL for all relative links on the page |

```html
<head>
  <meta charset="UTF-8">
  <title>My Portfolio</title>
  <link rel="stylesheet" href="style.css">
  <link rel="icon" href="favicon.ico">
  <style> body { margin: 0; } </style>
  <script src="app.js" defer></script>
  <base href="https://example.com/">
</head>
```

### 2.4 `<body>` Element

Everything visible lives here: text, images, links, tables, forms, multimedia.

```html
<body>
  <h1>Welcome</h1>
  <p>Some text.</p>
  <img src="photo.jpg" alt="A photo">
  <a href="about.html">About</a>
  <table>...</table>
  <form>...</form>
  <video src="clip.mp4" controls></video>
</body>
```

### 2.5 Meta Tags

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Learn HTML from scratch with examples.">
<meta name="keywords" content="HTML, web development, tutorial">
<meta name="author" content="Nibrit Berlin B">
<meta http-equiv="refresh" content="30">
```

| Purpose | Example |
|---|---|
| Character encoding | `<meta charset="UTF-8">` |
| Responsive viewport (mobile) | `<meta name="viewport" content="width=device-width, initial-scale=1.0">` |
| SEO description | `<meta name="description" content="...">` |
| SEO keywords (mostly obsolete for ranking now) | `<meta name="keywords" content="...">` |
| Author | `<meta name="author" content="...">` |
| Auto-refresh | `<meta http-equiv="refresh" content="30">` |

**Important attributes of `<meta>`:** `charset`, `name`, `content`, `http-equiv`

> 💡 **Tip**: Always include the viewport meta tag — without it, mobile browsers render pages as if on desktop, then shrink them, making text unreadably small.

---

## 3. HTML Tags

### 3.1 What is an HTML Tag?
A tag is a keyword enclosed in angle brackets (`< >`) that tells the browser how to treat the content that follows/is wrapped. Tags usually come in pairs: opening (`<p>`) and closing (`</p>`).

### 3.2 Types of Tags

**Paired / Container Tags** — need an opening and closing tag:
```html
<p>Paragraph text</p>
<div>Container</div>
<h1>Main heading</h1>
```

**Empty / Void Tags** — self-contained, no closing tag, no content:
```html
<br>
<hr>
<img src="cat.jpg" alt="Cat">
<input type="text">
<meta charset="UTF-8">
<link rel="stylesheet" href="style.css">
```
> In XHTML/strict styles these are self-closed: `<br />`, `<img ... />`. In HTML5 the trailing slash is optional.

### 3.3 Tags Based on Purpose

| Category | Examples |
|---|---|
| Structural | `<html>`, `<head>`, `<body>`, `<div>` |
| Text | `<p>`, `<span>`, `<h1>`–`<h6>` |
| Formatting | `<b>`, `<i>`, `<strong>`, `<em>`, `<mark>` |
| Semantic | `<header>`, `<nav>`, `<main>`, `<article>`, `<footer>` |
| List | `<ul>`, `<ol>`, `<li>`, `<dl>` |
| Table | `<table>`, `<tr>`, `<td>`, `<th>` |
| Form | `<form>`, `<input>`, `<select>`, `<button>` |
| Multimedia | `<img>`, `<audio>`, `<video>`, `<iframe>` |

---

## 4. HTML Elements

### 4.1 What is an HTML Element?
An element = opening tag + content + closing tag (or a self-contained void tag). Elements are the actual building blocks the DOM is made of.

```html
<h1>This whole thing is one element</h1>
```

### 4.2 Types of Elements

**Block-Level Elements** — start on a new line, take up full available width by default.
```html
<div>...</div>
<p>...</p>
<h1>...</h1> <!-- through h6 -->
<section>...</section>
<article>...</article>
<table>...</table>
<form>...</form>
```

**Inline Elements** — do not start a new line, only take up as much width as their content needs.
```html
<span>...</span>
<a href="#">...</a>
<img src="..." alt="...">
<strong>...</strong>
<em>...</em>
```

**Void Elements** — self-closing, cannot contain content: `<br>`, `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>`

### 4.3–4.5 Nested / Parent-Child / Sibling Elements

```html
<article>                 <!-- Parent -->
  <h2>Title</h2>            <!-- Child, sibling of <p> -->
  <p>Some <em>nested</em> emphasized text.</p>  <!-- <em> is nested inside <p> -->
</article>
```

### 4.6 Block vs Inline Elements

```mermaid
graph LR
    subgraph "Block-level (full width, new line)"
    B1["&lt;div&gt;"] --> B2["&lt;p&gt;"] --> B3["&lt;h1&gt;"]
    end
    subgraph "Inline (flows within text, no line break)"
    I1["&lt;span&gt;"] --- I2["&lt;a&gt;"] --- I3["&lt;strong&gt;"]
    end
```

| Block-Level | Inline |
|---|---|
| Starts on a new line | Stays in the flow of text |
| Takes full width by default | Takes only content's width |
| Can contain other block & inline elements | Can usually only contain inline elements |
| `width`/`height` CSS applies directly | `width`/`height` need `display: inline-block` to work |
| Examples: `div`, `p`, `ul`, `table` | Examples: `span`, `a`, `img`, `b` |

---

## 5. HTML Attributes

### 5.1 What Are Attributes?
Attributes provide **additional information** about an element. They live inside the opening tag and never appear in the closing tag.

### 5.2 Attribute Syntax
```html
<tagname attribute="value">Content</tagname>
```
- Always placed in the opening tag
- Value usually wrapped in double quotes (single quotes also valid)
- Multiple attributes are space-separated

```html
<a href="https://github.com" target="_blank" title="Visit GitHub">GitHub</a>
```

### 5.3 Global Attributes
Attributes that can be applied to **almost any** HTML element:

| Attribute | Purpose | Example |
|---|---|---|
| `id` | Unique identifier | `<div id="main">` |
| `class` | CSS/JS hook, reusable across elements | `<p class="highlight">` |
| `style` | Inline CSS | `<p style="color:red;">` |
| `title` | Tooltip text on hover | `<abbr title="HyperText Markup Language">HTML</abbr>` |
| `hidden` | Hides the element | `<div hidden>` |
| `lang` | Language of element's content | `<p lang="ta">` |
| `dir` | Text direction | `<p dir="rtl">` |
| `tabindex` | Keyboard tab order | `<div tabindex="0">` |
| `contenteditable` | Makes content editable in-browser | `<div contenteditable="true">` |
| `draggable` | Enables drag-and-drop | `<img draggable="true">` |
| `spellcheck` | Enables/disables browser spellcheck | `<textarea spellcheck="true">` |
| `data-*` | Custom data attributes for JS | `<li data-user-id="42">` |

### 5.4 Element-Specific Attributes

| Attribute | Used on | Purpose |
|---|---|---|
| `href` | `<a>`, `<link>` | URL to navigate/link to |
| `src` | `<img>`, `<script>`, `<video>` | Resource path |
| `alt` | `<img>` | Alternative text (accessibility, SEO) |
| `width`/`height` | `<img>`, `<video>`, `<canvas>` | Dimensions |
| `type` | `<input>`, `<button>`, `<script>` | Specifies subtype/behaviour |
| `name` | `<input>`, `<form>` | Identifier submitted with form data |
| `value` | `<input>`, `<option>` | Default/current value |
| `placeholder` | `<input>`, `<textarea>` | Hint text shown when empty |

### 5.5 Boolean Attributes
Present = `true`, absent = `false`. No value needed (though `attr="attr"` is also valid).

```html
<input type="text" disabled>
<input type="checkbox" checked>
<input type="text" required>
<input type="text" readonly>
<select multiple>...</select>
<input type="text" autofocus>
<option selected>Option A</option>
```

| Attribute | Effect |
|---|---|
| `disabled` | Field can't be interacted with or submitted |
| `required` | Form can't submit until filled |
| `readonly` | Visible/selectable but not editable |
| `checked` | Pre-checks checkbox/radio |
| `selected` | Pre-selects an `<option>` |
| `multiple` | Allows multiple file/option selection |
| `autofocus` | Automatically focuses element on page load |

---

## 6. HTML Headings and Paragraphs

### 6.1 Heading Tags
```html
<h1>Main Page Title (use only once per page)</h1>
<h2>Section Heading</h2>
<h3>Sub-section</h3>
<h4>Sub-sub-section</h4>
<h5>Rarely used</h5>
<h6>Smallest heading</h6>
```
> ⚠️ Don't skip levels (e.g., `h1` → `h4`) purely for smaller text — use CSS for size, and headings for document **outline/structure** (important for SEO and screen readers).

### 6.2 Paragraph Tag
```html
<p>This is a paragraph. Browsers automatically add space before and after it.</p>
```

### 6.3 Line Break
```html
<p>Roses are red<br>Violets are blue</p>
```
`<br>` forces a line break *within* content — don't use it to create paragraph spacing (use CSS margins instead).

### 6.4 Horizontal Rule
```html
<p>Section One</p>
<hr>
<p>Section Two</p>
```
`<hr>` renders a horizontal line, semantically representing a thematic break.

### 6.5 Preformatted Text
```html
<pre>
function greet() {
    console.log("Hello!");
}
</pre>
```
`<pre>` preserves whitespace, line breaks, and renders in a monospace font exactly as typed — commonly combined with `<code>`.

---

## 7. HTML Text Formatting Tags

### 7.1 Physical/Visual Formatting

```html
<b>Bold text</b>              <!-- visually bold, no extra meaning -->
<i>Italic text</i>            <!-- visually italic, no extra meaning -->
<u>Underlined text</u>        <!-- underline -->
<s>Strikethrough text</s>     <!-- no longer accurate/relevant -->
<sub>H<sub>2</sub>O</sub>     <!-- subscript -->
<sup>x<sup>2</sup></sup>      <!-- superscript -->
<small>Fine print</small>     <!-- smaller text -->
<mark>Highlighted</mark>      <!-- highlighted, like a highlighter pen -->
```

### 7.2 Semantic Formatting

```html
<strong>Important warning!</strong>   <!-- strong importance, bold by default -->
<em>Really emphasize this</em>        <!-- stress emphasis, italic by default -->
<del>Old price $50</del>              <!-- deleted/removed content -->
<ins>New price $40</ins>              <!-- inserted content -->
```

> **`<b>` vs `<strong>`** and **`<i>` vs `<em>`**: the visual result looks the same by default, but `<strong>`/`<em>` carry semantic meaning that screen readers announce with emphasis — prefer them over `<b>`/`<i>` unless you specifically want styling with *no* semantic weight.

### 7.3 Quotation Tags
```html
<p>As Einstein said, <q>Imagination is more important than knowledge.</q></p>

<blockquote cite="https://example.com/source">
  Long quoted passage that stands apart from the surrounding text.
</blockquote>
```
- `<q>` — short inline quote (browsers auto-add quotation marks)
- `<blockquote>` — longer, block-level quotation, often indented by default

### 7.4 Computer/Technical Text
```html
<p>Use the <code>console.log()</code> function.</p>
<p>Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.</p>
<p>Output: <samp>File not found</samp></p>
<p>The formula is <var>x</var> + <var>y</var> = <var>z</var></p>
```

### 7.5 Abbreviation and Citation
```html
<abbr title="HyperText Markup Language">HTML</abbr>
<p><cite>The Great Gatsby</cite> was written by F. Scott Fitzgerald.</p>
```

### 7.6 Text Direction
```html
<bdi>مرحبا</bdi> stays isolated from surrounding LTR text direction.
<bdo dir="rtl">This text is forced right-to-left</bdo>
```

---

## 8. HTML Semantic Tags

### 8.1 What is Semantic HTML?
Semantic HTML means using tags that clearly describe their **meaning/purpose** to both the browser and the developer — not just their appearance. `<header>` tells everyone "this is a header," while `<div>` tells nobody anything.

### 8.2 Semantic vs Non-Semantic Elements

```mermaid
graph TD
    HTML["&lt;body&gt;"] --> Header["&lt;header&gt; - site/page header"]
    HTML --> Nav["&lt;nav&gt; - navigation links"]
    HTML --> Main["&lt;main&gt; - primary unique content"]
    Main --> Article["&lt;article&gt; - self-contained content"]
    Main --> Section["&lt;section&gt; - thematic grouping"]
    HTML --> Aside["&lt;aside&gt; - tangential content/sidebar"]
    HTML --> Footer["&lt;footer&gt; - site/page footer"]
```

**Semantic Elements**: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`
**Non-Semantic Elements**: `<div>`, `<span>` (purely structural, no inherent meaning)

```html
<body>
  <header>
    <h1>My Blog</h1>
    <nav>
      <a href="/">Home</a>
      <a href="/about">About</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>Understanding Semantic HTML</h2>
      <p>Semantic tags improve accessibility and SEO...</p>
    </article>
    <aside>
      <h3>Related Posts</h3>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 My Blog</p>
  </footer>
</body>
```

### 8.3 Additional Semantic Elements
```html
<figure>
  <img src="chart.png" alt="Sales chart">
  <figcaption>Fig 1. Quarterly sales growth</figcaption>
</figure>

<details>
  <summary>Click to expand</summary>
  <p>Hidden content revealed on click — no JavaScript needed!</p>
</details>

<time datetime="2026-07-16">July 16, 2026</time>

<address>
  Contact: <a href="mailto:test@example.com">test@example.com</a>
</address>

<p>This is <mark>highlighted</mark> for relevance.</p>
```

### 8.4 Benefits of Semantic HTML
- **Accessibility** — screen readers announce landmarks (e.g., "navigation", "main content") so users can jump directly to sections
- **SEO** — search engines weigh content inside `<article>`/`<h1>` more meaningfully than generic `<div>`s
- **Code readability** — developers instantly understand page structure
- **Maintainability** — easier to update/debug a clearly labeled structure
- **Screen-reader support** — landmark navigation, better announcement of content type

---

## 9. Lists in HTML

### 9.1 Unordered List
```html
<ul>
  <li>Apples</li>
  <li>Bananas</li>
  <li>Cherries</li>
</ul>
```
**Marker styles (via CSS `list-style-type`)**: `disc` (default), `circle`, `square`, `none`
```css
ul { list-style-type: square; }
```

### 9.2 Ordered List
```html
<ol type="1" start="1">
  <li>Preheat oven</li>
  <li>Mix ingredients</li>
  <li>Bake for 30 minutes</li>
</ol>
```

**Ordered list `type` values**

| Value | Renders as |
|---|---|
| `1` | 1, 2, 3 (default) |
| `A` | A, B, C |
| `a` | a, b, c |
| `I` | I, II, III |
| `i` | i, ii, iii |

**Important attributes**: `type`, `start` (starting number), `reversed` (counts down), `value` (on individual `<li>` to jump the count)

```html
<ol reversed>
  <li value="3">Third</li>
  <li>Second</li>
  <li>First</li>
</ol>
```

### 9.3 Description List
```html
<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language</dd>
  <dt>CSS</dt>
  <dd>Cascading Style Sheets</dd>
</dl>
```
`<dl>` = description list, `<dt>` = term, `<dd>` = description/definition.

### 9.4 Nested Lists
```html
<ul>
  <li>Frontend
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>
  </li>
  <li>Backend
    <ol>
      <li>Java</li>
      <li>Spring Boot</li>
    </ol>
  </li>
</ul>
```
Nested lists can mix `<ul>` and `<ol>` freely — the inner list must be placed **inside** the `<li>` of the outer list.

---

## 10. Anchor Tag and Hyperlinks

### 10.1 Anchor Tag
```html
<a href="https://github.com/nibrit">Visit my GitHub</a>
```

### 10.2 `href` Attribute
Defines the destination — a URL, a file path, an email, a phone number, or a page section.

### 10.3 Types of Links
```html
<!-- External -->
<a href="https://developer.mozilla.org">MDN Docs</a>

<!-- Internal (relative) -->
<a href="about.html">About Us</a>

<!-- Absolute path -->
<a href="/projects/cipher/index.html">Cipher Project</a>

<!-- Page-section (fragment) -->
<a href="#contact">Jump to Contact</a>

<!-- Email link -->
<a href="mailto:hello@example.com">Email Me</a>

<!-- Telephone link -->
<a href="tel:+911234567890">Call Us</a>

<!-- Download link -->
<a href="resume.pdf" download>Download Resume</a>
```

### 10.4 Important Anchor Attributes

| Attribute | Purpose |
|---|---|
| `href` | Destination URL |
| `target` | Where to open the link |
| `title` | Tooltip on hover |
| `download` | Forces download instead of navigation |
| `rel` | Relationship to linked resource (e.g., `noopener`, `nofollow`) |
| `hreflang` | Language of linked resource |
| `type` | MIME type of linked resource |

### 10.5 `target` Values

| Value | Behavior |
|---|---|
| `_self` | Opens in same tab (default) |
| `_blank` | Opens in new tab/window |
| `_parent` | Opens in parent frame |
| `_top` | Opens in the topmost frame (breaks out of all frames) |

```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">Open in new tab</a>
```
> 🔒 Always pair `target="_blank"` with `rel="noopener noreferrer"` — prevents the new page from accessing `window.opener` (a security/performance best practice).

### 10.6 Fragment Links
```html
<a href="#section2">Go to Section 2</a>
...
<h2 id="section2">Section 2</h2>
```
Uses the target element's `id` to scroll directly to it — works within the same page.

### 10.7 Link States (styled via CSS pseudo-classes)
```css
a:link    { color: blue; }    /* unvisited */
a:visited { color: purple; }  /* already visited */
a:hover   { color: red; }     /* mouse hovering */
a:active  { color: orange; }  /* being clicked */
```
> Order matters! Remember **LVHA**: Link → Visited → Hover → Active.

---

## 11. Image Tag

### 11.1 `<img>` Tag
```html
<img src="profile.jpg" alt="Profile picture of Nibrit" width="200" height="200">
```

### 11.2 Important Attributes

| Attribute | Purpose |
|---|---|
| `src` | Path to the image file |
| `alt` | Alternative text — shown if image fails to load, read aloud by screen readers, crucial for SEO |
| `width` / `height` | Dimensions (prevents layout shift while loading) |
| `title` | Tooltip on hover |
| `loading` | `lazy` (load only when near viewport) or `eager` (default, load immediately) |

```html
<img src="banner.jpg" alt="Site banner" loading="lazy">
```

### 11.3 Image Paths
```html
<img src="/images/logo.png" alt="Logo">      <!-- Absolute path (from domain root) -->
<img src="images/logo.png" alt="Logo">       <!-- Relative path (from current file) -->
<img src="https://cdn.example.com/logo.png" alt="Logo"> <!-- Absolute URL -->
```

### 11.4 Common Image Formats

| Format | Best for |
|---|---|
| JPEG/JPG | Photos (lossy compression, small file size) |
| PNG | Images needing transparency, sharp edges |
| GIF | Simple animations, limited colors |
| SVG | Vector graphics/icons — scales infinitely without quality loss |
| WebP | Modern format, great compression, supports transparency + animation |
| AVIF | Newest format, even better compression than WebP |

### 11.5 Image as a Link
```html
<a href="https://github.com/nibrit">
  <img src="github-icon.png" alt="GitHub profile">
</a>
```

### 11.6 Figure and Caption
```html
<figure>
  <img src="graph.png" alt="Growth graph">
  <figcaption>Figure 1: User growth over 6 months</figcaption>
</figure>
```

### 11.7 Responsive Images
```html
<picture>
  <source media="(max-width: 600px)" srcset="small.jpg">
  <source media="(max-width: 1200px)" srcset="medium.jpg">
  <img src="large.jpg" alt="Responsive example">
</picture>

<img
  src="photo-800.jpg"
  srcset="photo-400.jpg 400w, photo-800.jpg 800w, photo-1200.jpg 1200w"
  sizes="(max-width: 600px) 400px, 800px"
  alt="Responsive with srcset">
```
- `<picture>`/`<source>` — serve different images per condition (art direction)
- `srcset` — lets browser pick the best resolution image
- `sizes` — tells browser how much space the image will occupy at different viewport widths

### 11.8 Image Maps
```html
<img src="workmap.jpg" alt="Office map" usemap="#officemap">

<map name="officemap">
  <area shape="rect" coords="0,0,100,100" href="room1.html" alt="Room 1">
  <area shape="circle" coords="200,150,50" href="room2.html" alt="Room 2">
  <area shape="poly" coords="300,10,350,80,290,90" href="room3.html" alt="Room 3">
</map>
```
**Area shapes**: `rect` (rectangle), `circle`, `poly` (polygon) — clickable regions inside a single image.

---

## 12. HTML Tables

### 12.1 Basic Table Tags
```html
<table>
  <tr>
    <th>Name</th>
    <th>Score</th>
  </tr>
  <tr>
    <td>Nibrit</td>
    <td>95</td>
  </tr>
</table>
```
- `<table>` — the table container
- `<tr>` — table row
- `<th>` — header cell (bold, centered by default)
- `<td>` — standard data cell

### 12.2 Table Structure
```html
<table>
  <caption>Student Marks</caption>
  <thead>
    <tr><th>Name</th><th>Subject</th><th>Marks</th></tr>
  </thead>
  <tbody>
    <tr><td>Nibrit</td><td>Java</td><td>92</td></tr>
    <tr><td>Aravind</td><td>Java</td><td>88</td></tr>
  </tbody>
  <tfoot>
    <tr><td colspan="2">Average</td><td>90</td></tr>
  </tfoot>
</table>
```

```mermaid
graph TD
    T["&lt;table&gt;"] --> Cap["&lt;caption&gt; - title"]
    T --> Head["&lt;thead&gt; - header row(s)"]
    T --> Body["&lt;tbody&gt; - data rows"]
    T --> Foot["&lt;tfoot&gt; - summary row(s)"]
    Head --> TR1["&lt;tr&gt; -> &lt;th&gt;"]
    Body --> TR2["&lt;tr&gt; -> &lt;td&gt;"]
```

### 12.3 Table Cell Merging
```html
<table>
  <tr>
    <th colspan="2">Full Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>First</td>
    <td>Last</td>
    <td rowspan="2">25</td>
  </tr>
  <tr>
    <td>Nibrit</td>
    <td>Berlin</td>
  </tr>
</table>
```
- `colspan="n"` — merges n **columns** into one cell
- `rowspan="n"` — merges n **rows** into one cell

### 12.4 Table Accessibility
```html
<table>
  <tr>
    <th scope="col">Name</th>
    <th scope="col">Score</th>
  </tr>
  <tr>
    <th scope="row">Nibrit</th>
    <td>95</td>
  </tr>
</table>
```
- `scope="col"` / `scope="row"` — tells screen readers whether a header applies to a column or row
- Always include a `<caption>` and proper `<th>` headings for accessible tables

### 12.5 Types of Tables
```html
<!-- Simple table -->
<table><tr><td>A</td><td>B</td></tr></table>

<!-- Table with headers -->
<table><tr><th>Header</th></tr><tr><td>Data</td></tr></table>

<!-- Table with merged rows/columns -->
<table><tr><td rowspan="2">Merged</td><td>1</td></tr><tr><td>2</td></tr></table>

<!-- Nested table -->
<table>
  <tr>
    <td>
      <table><tr><td>Inner table</td></tr></table>
    </td>
  </tr>
</table>
```

---

## 13. HTML Forms

### 13.1 Introduction to Forms
Forms collect user input (text, choices, files) and send it to a server for processing (login, search, checkout, etc.).

### 13.2 `<form>` Element
```html
<form action="/submit" method="POST">
  <input type="text" name="username">
  <button type="submit">Submit</button>
</form>
```

### 13.3 Important Form Attributes

| Attribute | Purpose |
|---|---|
| `action` | URL where form data is sent |
| `method` | HTTP method: `GET` or `POST` |
| `enctype` | How data is encoded (needed for file uploads) |
| `target` | Where response loads (like anchor's `target`) |
| `autocomplete` | Enable/disable browser autofill |
| `novalidate` | Skips built-in HTML5 validation |
| `name` | Identifies the form (esp. for scripting) |

### 13.4 HTTP Form Methods
```html
<form action="/search" method="GET">   <!-- data appears in URL -->
<form action="/login" method="POST">   <!-- data sent in request body -->
```

### 13.5 GET vs POST

| | GET | POST |
|---|---|---|
| Data location | Appended to URL (`?key=value`) | Sent in request body |
| Visibility | Visible in address bar/history | Hidden from URL |
| Data limit | Limited (~2000 chars) | Large payloads allowed |
| Use case | Search, filtering, bookmarkable pages | Login, file upload, sensitive data |
| Caching | Can be cached/bookmarked | Not cached |

### 13.6 Form Encoding Types
```html
<form method="POST" enctype="multipart/form-data">   <!-- file uploads -->
<form method="POST" enctype="application/x-www-form-urlencoded"> <!-- default, text data -->
<form method="POST" enctype="text/plain">              <!-- debugging only -->
```

---

## 14. HTML Form Elements

### 14.1 `<input>`
The most versatile form control — its behavior changes entirely based on `type`.

### 14.2 Input Types

**Text Inputs**
```html
<input type="text" placeholder="Full name">
<input type="password" placeholder="Password">
<input type="email" placeholder="you@example.com">
<input type="search" placeholder="Search...">
<input type="tel" placeholder="+91 9876543210">
<input type="url" placeholder="https://example.com">
```

**Numeric Inputs**
```html
<input type="number" min="1" max="10" step="1">
<input type="range" min="0" max="100" value="50">
```

**Date and Time Inputs**
```html
<input type="date">
<input type="time">
<input type="datetime-local">
<input type="month">
<input type="week">
```

**Selection Inputs**
```html
<input type="radio" name="gender" value="male"> Male
<input type="radio" name="gender" value="female"> Female
<input type="checkbox" name="subscribe" checked> Subscribe
```

**File and Color Inputs**
```html
<input type="file" accept=".pdf,.docx">
<input type="color" value="#4f46e5">
```

**Button Inputs**
```html
<input type="submit" value="Submit Form">
<input type="reset" value="Clear Form">
<input type="button" value="Click Me">
<input type="image" src="submit-icon.png" alt="Submit">
```

**Special Input**
```html
<input type="hidden" name="csrf_token" value="abc123">
```

### 14.3 `<label>`
```html
<label for="email">Email:</label>
<input type="email" id="email" name="email">
```
The `for` attribute must match the input's `id` — clicking the label then focuses/activates the input (great for accessibility and larger click targets, especially checkboxes).

### 14.4 `<textarea>`
```html
<textarea rows="5" cols="40" maxlength="500" placeholder="Write your message..."></textarea>
```

### 14.5 `<select>` / 14.6 `<option>` / 14.7 `<optgroup>`
```html
<select name="language">
  <optgroup label="Programming">
    <option value="java">Java</option>
    <option value="python">Python</option>
  </optgroup>
  <optgroup label="Spoken">
    <option value="ta" selected>Tamil</option>
    <option value="de">German</option>
  </optgroup>
</select>
```

### 14.8 `<button>`

**Button Types**
```html
<button type="submit">Submit</button>  <!-- default, submits the form -->
<button type="reset">Reset</button>    <!-- clears the form -->
<button type="button">Click</button>   <!-- does nothing on its own, used with JS -->
```

### 14.9 `<fieldset>` / 14.10 `<legend>`
```html
<fieldset>
  <legend>Personal Details</legend>
  <label for="name">Name:</label>
  <input type="text" id="name">
</fieldset>
```
`<fieldset>` visually/semantically groups related fields; `<legend>` gives the group a caption.

### 14.11 `<datalist>`
```html
<input list="browsers" name="browser">
<datalist id="browsers">
  <option value="Chrome">
  <option value="Firefox">
  <option value="Safari">
</datalist>
```
Provides an autocomplete dropdown of suggestions while still allowing free text.

### 14.12 `<output>`
```html
<form oninput="result.value=parseInt(a.value)+parseInt(b.value)">
  <input type="number" id="a" value="0"> +
  <input type="number" id="b" value="0"> =
  <output name="result" for="a b">0</output>
</form>
```

### 14.13 `<progress>` / 14.14 `<meter>`
```html
<progress value="70" max="100"></progress>   <!-- task completion -->
<meter value="0.6" min="0" max="1">60%</meter> <!-- known-range measurement (e.g. disk usage) -->
```

---

## 15. Form Input Attributes

### 15.1 Basic Attributes
```html
<input type="text" name="username" value="" placeholder="Enter username" size="30">
```

### 15.2 Validation Attributes
```html
<input type="text" required minlength="3" maxlength="20">
<input type="number" min="1" max="100" step="5">
<input type="text" pattern="[A-Za-z]{3,}" title="At least 3 letters">
```

| Attribute | Purpose |
|---|---|
| `required` | Field must be filled before submit |
| `min` / `max` | Range limits (numbers, dates) |
| `minlength` / `maxlength` | Character count limits (text) |
| `pattern` | Regex the value must match |
| `step` | Increment step for numeric/range/date inputs |

### 15.3 State Attributes
```html
<input type="text" disabled>
<input type="text" readonly>
<input type="checkbox" checked>
<option selected>Default</option>
```

### 15.4 Behaviour Attributes
```html
<input type="text" autofocus>
<input type="text" autocomplete="off">
<select multiple></select>
```

### 15.5 File Attributes
```html
<input type="file" accept="image/png, image/jpeg">
<input type="file" accept=".pdf" multiple>
```

---

## 16. HTML Multimedia

### 16.1 Audio Tag
```html
<audio controls autoplay loop muted preload="auto">
  <source src="song.mp3" type="audio/mpeg">
  <source src="song.ogg" type="audio/ogg">
  Your browser does not support audio.
</audio>
```

| Attribute | Purpose |
|---|---|
| `src` | Audio file path |
| `controls` | Shows play/pause/volume UI |
| `autoplay` | Starts automatically (often blocked by browsers unless muted) |
| `loop` | Repeats when finished |
| `muted` | Starts muted |
| `preload` | `auto`, `metadata`, or `none` — hints how much to preload |

### 16.2 Video Tag
```html
<video controls width="640" height="360" poster="thumbnail.jpg" preload="metadata">
  <source src="movie.mp4" type="video/mp4">
  <source src="movie.webm" type="video/webm">
  Your browser does not support video.
</video>
```

| Attribute | Purpose |
|---|---|
| `src` | Video file path |
| `controls` | Shows playback controls |
| `autoplay` | Auto-starts (requires `muted` in most browsers) |
| `loop` | Replays automatically |
| `muted` | Starts without sound |
| `poster` | Thumbnail shown before playback |
| `width`/`height` | Player dimensions |
| `preload` | Preload hint |

### 16.3 Source Tag
```html
<video controls>
  <source src="movie.mp4" type="video/mp4">
  <source src="movie.ogg" type="video/ogg">
</video>
```
`<source>` lets the browser pick the first supported format — used inside `<audio>`, `<video>`, and `<picture>`.

### 16.4 Track Tag
```html
<video controls>
  <source src="movie.mp4" type="video/mp4">
  <track src="subtitles_en.vtt" kind="subtitles" srclang="en" label="English">
  <track src="captions_en.vtt" kind="captions" srclang="en" label="English CC">
</video>
```

**Track kinds**: `subtitles`, `captions`, `descriptions`, `chapters`, `metadata`

### 16.5 Embedding External Content
```html
<iframe
  src="https://www.youtube.com/embed/dQw4w9WgXcQ"
  width="560" height="315"
  allow="autoplay; encrypted-media"
  allowfullscreen
  loading="lazy">
</iframe>
```

| Attribute | Purpose |
|---|---|
| `src` | URL of the embedded page |
| `width`/`height` | Frame dimensions |
| `allow` | Feature policy (camera, autoplay, etc.) |
| `allowfullscreen` | Permits fullscreen mode |
| `loading` | `lazy` or `eager` |

### 16.6 Other Embedding Elements
```html
<embed src="file.pdf" type="application/pdf" width="600" height="400">

<object data="chart.svg" type="image/svg+xml" width="300" height="200">
  Fallback content if SVG can't load
</object>
```

---

## 17. Marquee Tag

> ⚠️ **`<marquee>` is obsolete and non-standard.** Study it for legacy syllabi/exams only — never use it in production. Use CSS animations instead.

### 17.1 `<marquee>` Tag
```html
<marquee>This text scrolls automatically!</marquee>
```

### 17.2 Marquee Direction Types
```html
<marquee direction="left">...</marquee>
<marquee direction="right">...</marquee>
<marquee direction="up">...</marquee>
<marquee direction="down">...</marquee>
```

### 17.3 Marquee Behaviour Types
```html
<marquee behavior="scroll">...</marquee>   <!-- continuous loop -->
<marquee behavior="slide">...</marquee>    <!-- slides in, stops at edge -->
<marquee behavior="alternate">...</marquee><!-- bounces back and forth -->
```

### 17.4 Marquee Attributes
```html
<marquee direction="left" behavior="alternate" scrollamount="10" scrolldelay="50"
          loop="3" width="400" height="50" bgcolor="#f0f0f0">
  Legacy scrolling text
</marquee>
```
Attributes: `direction`, `behavior`, `scrollamount`, `scrolldelay`, `loop`, `width`, `height`, `bgcolor`

### 17.5 Modern Alternatives (recommended)
```css
@keyframes scroll-left {
  from { transform: translateX(100%); }
  to   { transform: translateX(-100%); }
}
.scrolling-text {
  white-space: nowrap;
  animation: scroll-left 8s linear infinite;
}
```
Use **CSS animations**, **CSS transitions**, and **`@keyframes`** for any scrolling/moving text today.

---

## 18. HTML Comments

### Comment Syntax
```html
<!-- This is a single-line comment -->

<!--
  This is a
  multi-line comment
-->

<p>Visible</p>
<!-- <p>This paragraph is hidden from the page</p> -->
```

**Uses of comments**
- Explaining tricky sections of markup for future readers (including yourself)
- Temporarily disabling/hiding code while debugging
- Marking TODOs: `<!-- TODO: replace placeholder image -->`
- Labeling large section boundaries in long files: `<!-- ===== FOOTER ===== -->`

> Comments are stripped from rendering but are still visible in "View Source" — never put sensitive info (API keys, passwords) in HTML comments.

---

## 19. HTML Special Characters and Entities

### 19.1 HTML Entities
Some characters have special meaning in HTML (like `<` starting a tag), so they need to be "escaped" using entities.

```html
<p>5 &lt; 10 and 10 &gt; 5</p>
<p>Tom &amp; Jerry</p>
<p>She said &quot;Hello&quot;</p>
<p>&copy; 2026 Nibrit</p>
<p>&reg; Registered Trademark</p>
<p>Click here&nbsp;&nbsp;to continue</p> <!-- non-breaking space -->
```

| Entity | Renders as | Meaning |
|---|---|---|
| `&lt;` | `<` | less than |
| `&gt;` | `>` | greater than |
| `&amp;` | `&` | ampersand |
| `&quot;` | `"` | double quote |
| `&copy;` | © | copyright |
| `&reg;` | ® | registered trademark |
| `&nbsp;` | (space) | non-breaking space |

### 19.2 Entity Names
Named references like `&amp;`, `&copy;`, `&hearts;` (♥), `&trade;` (™) — easier to remember than numeric codes.

### 19.3 Numeric Character References
```html
<p>&#60; is the same as &lt;</p>       <!-- decimal -->
<p>&#x3C; is the same as &lt;</p>      <!-- hexadecimal -->
<p>&#9829; renders a heart: &#9829;</p>
```

---

## 20. HTML IDs and Classes

### 20.1 `id` Attribute
```html
<div id="header">Unique — only one element on the page should use this id</div>
```
Used for: CSS targeting (`#header`), JavaScript (`document.getElementById()`), and fragment links (`#header`).

### 20.2 `class` Attribute
```html
<p class="highlight">Reusable across many elements</p>
<p class="highlight">Also styled the same way</p>
```

### 20.3 ID vs Class

| | `id` | `class` |
|---|---|---|
| Uniqueness | Must be unique per page | Reusable on many elements |
| CSS selector | `#header` | `.highlight` |
| Specificity | Higher (harder to override) | Lower |
| Typical use | Single unique element, page anchors | Reusable styling/grouping |

### 20.4 Multiple Classes
```html
<div class="card shadow rounded">
  Applies three separate style rules at once
</div>
```
```css
.card { padding: 20px; }
.shadow { box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
.rounded { border-radius: 12px; }
```

### 20.5 Using IDs for Page Navigation
```html
<nav>
  <a href="#skills">Skills</a>
  <a href="#projects">Projects</a>
</nav>

<section id="skills">...</section>
<section id="projects">...</section>
```

---

## 21. HTML Containers

### 21.1 `<div>`
A **block-level**, generic container with no semantic meaning — used to group content for styling/layout.
```html
<div class="card">
  <h3>Title</h3>
  <p>Description text.</p>
</div>
```

### 21.2 `<span>`
An **inline**, generic container — used to style/target a small piece of text within a larger block.
```html
<p>The price is <span class="price">$49.99</span> today only.</p>
```

### 21.3 Div vs Span

| `<div>` | `<span>` |
|---|---|
| Block-level | Inline |
| Groups larger sections | Wraps small inline text/elements |
| Starts a new line | Flows within existing text |

### 21.4 Block vs Inline Containers
Use `<div>` when structuring **layout** (rows, cards, sections). Use `<span>` when styling **part of a sentence** (a colored word, an icon next to text) without breaking the line flow.

---

## 22. HTML5 Interactive Elements

### `<details>` and `<summary>`
```html
<details>
  <summary>What is Spring Boot?</summary>
  <p>Spring Boot is a Java framework that simplifies building production-ready Spring applications.</p>
</details>
```
Creates a native, JS-free expand/collapse widget — perfect for FAQs.

### `<dialog>`
```html
<dialog id="myDialog">
  <p>This is a native modal dialog!</p>
  <button onclick="document.getElementById('myDialog').close()">Close</button>
</dialog>

<button onclick="document.getElementById('myDialog').showModal()">Open Dialog</button>
```
`<dialog>` provides a built-in modal (with backdrop via `showModal()`) without needing a custom-built overlay in CSS/JS.

---

## 23. HTML Best Practices

```html
<!-- ✅ GOOD -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Best Practices Example</title>
</head>
<body>
    <header>
        <h1>Page Title</h1>
    </header>
    <main>
        <img src="cat.jpg" alt="Orange tabby cat sitting on a windowsill">
        <label for="email">Email</label>
        <input type="email" id="email" name="email" required>
    </main>
</body>
</html>
```

| Practice | Why |
|---|---|
| **Proper indentation** | Readability, easier debugging |
| **Lowercase tag names** | Convention, XHTML compatibility, consistency |
| **Proper nesting** | `<div><p></p></div>` not `<div><p></div></p>` — invalid nesting breaks rendering |
| **Closing required tags** | Prevents unpredictable browser auto-correction |
| **Meaningful semantic tags** | Use `<nav>`/`<article>` over generic `<div>` where applicable |
| **Meaningful `alt` text** | Accessibility + SEO (describe the image, don't just say "image") |
| **Accessible forms** | Every input has an associated `<label>` |
| **Using labels correctly** | `for` matches input's `id` |
| **Avoiding deprecated tags** | `<font>`, `<center>`, `<marquee>` etc. — use CSS instead |
| **Separating HTML, CSS, JS** | External `.css`/`.js` files over inline styles/scripts — better caching, maintainability |

---

## 24. Deprecated and Obsolete HTML Tags

> Study these mainly for legacy code maintenance and exams — never use them in new projects.

```html
<marquee>Scrolling text</marquee>
<font color="red" size="5">Old-school styled text</font>
<center>Centered content</center>
<big>Bigger text</big>
<strike>Strikethrough text</strike>
<tt>Teletype/monospace text</tt>

<frameset cols="50%,50%">
  <frame src="left.html">
  <frame src="right.html">
  <noframes>Your browser does not support frames.</noframes>
</frameset>
```

| Deprecated Tag | Modern Replacement |
|---|---|
| `<font>` | CSS `font-family`, `color`, `font-size` |
| `<center>` | CSS `text-align: center` or Flexbox/Grid centering |
| `<marquee>` | CSS `@keyframes` animation |
| `<big>` | CSS `font-size` |
| `<strike>` | `<s>` or CSS `text-decoration: line-through` |
| `<tt>` | CSS `font-family: monospace` or `<code>` |
| `<frameset>`/`<frame>`/`<noframes>` | `<iframe>`, or CSS **Flexbox**/**Grid** layouts |

**Modern replacements at a glance**
- CSS styling (all presentational tags)
- Flexbox — 1-dimensional layouts
- CSS Grid — 2-dimensional layouts
- CSS animations — replaces `<marquee>` and other movement effects

---

## 📎 Quick Reference: Cheat Sheet Summary

```mermaid
mindmap
  root((HTML))
    Structure
      DOCTYPE
      html/head/body
      meta tags
    Text
      headings h1-h6
      p, br, hr
      formatting b/i/strong/em
    Semantic
      header/nav/main
      article/section/aside/footer
    Lists
      ul/ol/li
      dl/dt/dd
    Media
      img
      audio/video
      iframe
    Links
      a href
      target/rel
    Tables
      table/tr/th/td
      thead/tbody/tfoot
    Forms
      form/input/select
      label/button
      validation attrs
```

---

*Notes compiled for structured self-study — pair this with hands-on practice: rebuild each example from memory, then inspect real websites with browser DevTools to see these concepts in production.*
