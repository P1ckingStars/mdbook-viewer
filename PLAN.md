# mdbook-viewer

A lightweight, high-performance, view-only markdown book viewer.

## Problem

Math-heavy markdown courses (like type theory notes with hundreds of LaTeX expressions) need a clean reading experience. Obsidian is heavyweight and editor-focused. We want something that works like reading a book: table of contents, sequential navigation, clean typography, fast math rendering.

## Design Principles

- **Zero build step**: No npm install, no bundler, no compilation
- **Four files total**: server, HTML shell, CSS, client JS
- **Single command launch**: `node viewer.mjs /path/to/content`
- **View only**: No editing, no state, no database
- **Instant startup**: Scan files and serve, nothing more

## Architecture

```
mdbook-viewer/
├── viewer.mjs          # Node.js HTTP server (~250 lines)
└── public/
    ├── index.html      # SPA shell with CDN links (~50 lines)
    ├── style.css       # Book typography + layout (~350 lines)
    └── app.js          # Client SPA logic (~300 lines)
```

## Server (`viewer.mjs`)

Uses only built-in Node.js modules: `http`, `fs`, `path`, `url`.

### Startup

1. Takes content directory as CLI argument
2. Recursively scans for `.md` files
3. Extracts YAML frontmatter from each file (regex parser, no library)
4. Builds a **manifest**: hierarchical table of contents + flat reading order
5. Starts HTTP server on `localhost:3000`

### Endpoints

| Route | Response |
|-------|----------|
| `GET /` | `index.html` |
| `GET /style.css` | CSS |
| `GET /app.js` | Client JS |
| `GET /api/manifest` | JSON manifest (TOC structure + reading order) |
| `GET /api/page?path=<relative>` | Raw markdown content of one file |

### Key Details

- Files re-read from disk on each request (picks up edits without restart)
- Path traversal prevention: validates requested path against known file set
- Manifest cached in memory (~10KB, computed once at startup)
- Binds to localhost only

### Frontmatter Parser

Simple regex extraction -- no YAML library needed because the frontmatter is trivially structured:

```javascript
function parseFrontmatter(content) {
  const match = content.match(/^---\n([\s\S]*?)\n---/);
  if (!match) return { title: null, tags: [], body: content };
  const raw = match[1];
  const titleMatch = raw.match(/title:\s*"(.+?)"/);
  const tagsMatch = raw.match(/tags:\n((?:\s+-\s+.+\n?)*)/);
  return {
    title: titleMatch?.[1] || null,
    tags: tagsMatch?.[1]?.match(/- (.+)/g)?.map(t => t.replace(/^- /, '').trim()) || [],
    body: content.slice(match[0].length + 1)
  };
}
```

## Reading Order

Derived deterministically from the filesystem -- no configuration file needed.

### Section Order

1. **Course Overview**: Root-level files (README first, then alphabetical)
2. **Module 00** through **Module 10**: One section per `modules/NN_*` directory
3. **Projects**: Grouped by subdirectory
4. **Resources**: Alphabetical

### Within Each Module

1. Module index file (basename matches directory name, e.g., `02_stlc.md`)
2. Lectures: `lecture_NNa_*`, `lecture_NNb_*`, `lecture_NNc_*`, `lecture_NNd_*`
3. Recitation: `recitation_NN_*`
4. Homework: `hwNN_*`

The naming convention already sorts correctly with `localeCompare`.

### Within Projects

Special sort: `spec.md` first, then `milestone_*` by number, then `final_report.md`.

### Manifest Shape

```json
{
  "title": "Course Title (from README frontmatter)",
  "sections": [
    {
      "title": "Module 02: Simply Typed Lambda Calculus",
      "pages": [
        { "path": "modules/02_stlc/02_stlc.md", "title": "Module 02: ..." },
        { "path": "modules/02_stlc/lecture_02a_stlc.md", "title": "Lecture 02a: ..." },
        ...
      ]
    },
    ...
  ],
  "flatOrder": ["README.md", ..., "modules/00_foundations/00_foundations.md", ...]
}
```

`flatOrder` is a flat array of all paths in reading order, used for prev/next navigation.

## Frontend (`app.js`)

### Routing

Hash-based SPA routing: `http://localhost:3000/#/modules/02_stlc/lecture_02a_stlc.md`

Empty hash defaults to `README.md`.

### Page Load Pipeline

1. Fetch raw markdown from `/api/page?path=...`
2. Strip YAML frontmatter (same regex as server)
3. Rewrite internal links: `[text](relative/path.md)` becomes `[text](#/resolved/path.md)`
4. Render with markdown-it (configured with KaTeX + highlight.js)
5. Insert into `#page` element
6. Scroll to top
7. Update sidebar active state, prev/next links, document title

### Link Rewriting

```javascript
function rewriteLinks(markdown, currentPath) {
  const currentDir = currentPath.substring(0, currentPath.lastIndexOf('/') + 1);
  return markdown.replace(/\]\(([^)]+\.md(?:#[^)]*)?)\)/g, (match, href) => {
    if (href.startsWith('http')) return match;
    const resolved = resolvePath(currentDir, href);
    return `](#/${resolved})`;
  });
}
```

Handles `../` relative paths. Preserves anchor-only links (`#section`).

### Heading IDs

markdown-it doesn't add `id` attributes to headings by default. A custom renderer rule slugifies heading text and adds `id` attributes, enabling anchor links within pages.

### Sidebar TOC

- Each section is a collapsible `<details>` element
- Pages listed as `<a href="#/path">Title</a>`
- Active page gets `active` class (highlighted)
- Active section auto-expands
- Active link scrolls into view

### Navigation

- Prev/next links at page bottom, showing destination page title
- Keyboard: `Alt+Left` / `Alt+Right` for prev/next

### Zoom (Font Size Control)

Keyboard shortcuts to adjust content font size for readability:

- `Ctrl+=` / `Ctrl++`: Zoom in (increase font size)
- `Ctrl+-`: Zoom out (decrease font size)
- `Ctrl+0`: Reset to default size (17px)

Implementation:
- Adjusts `font-size` on `#content` element in 2px steps
- Range clamped to 12px–32px to prevent extreme sizes
- Current zoom level persisted in `localStorage` and restored on load
- `e.preventDefault()` to override browser's native zoom on these keys

### markdown-it Configuration

```javascript
const md = markdownit({
  html: false,
  linkify: true,
  typographer: true,
  highlight: (str, lang) => {
    if (lang && hljs.getLanguage(lang)) {
      return hljs.highlight(str, { language: lang }).value;
    }
    return ''; // No highlighting for unlabeled blocks (often ASCII art)
  }
});

md.use(texmath, {
  engine: katex,
  delimiters: 'dollars',
  katexOptions: { throwOnError: false, strict: false }
});
```

## CDN Libraries

| Library | Purpose | Size |
|---------|---------|------|
| markdown-it 14 | Markdown parsing | ~100KB |
| KaTeX 0.16 | LaTeX math rendering (fast) | ~300KB |
| markdown-it-texmath 1.0 | Bridges `$`/`$$` to KaTeX | ~10KB |
| highlight.js 11 (common) | Code syntax highlighting | ~200KB |
| + ocaml, haskell, lisp, coq, lean | Extra language packs | ~50KB |

All CDN-loaded, browser-cached after first visit. Total: ~660KB on first load, cached thereafter.

KaTeX chosen over MathJax for performance: ~1ms per expression vs ~10ms. Critical for pages with 200+ math expressions.

## Layout and Typography (`style.css`)

### Two-Panel Layout

```
+------------------+--------------------------------------------+
|   Sidebar        |              Content Area                   |
|   (280px fixed)  |   (max-width 780px, centered)               |
|                  |                                            |
|  [Book Title]    |  [Article content with math, code, tables] |
|                  |                                            |
|  [TOC]           |  [Prev | Next]                             |
|   Module 00      |                                            |
|     Lecture 00a  |                                            |
|     Lecture 00b  |                                            |
|   Module 01      |                                            |
|     ...          |                                            |
+------------------+--------------------------------------------+
```

### Typography

- Font: system font stack (no web font downloads)
- Code: `SFMono-Regular, Consolas, Liberation Mono, Menlo, monospace`
- Base size: 17px, line height: 1.7 (comfortable for dense math text)
- Content max-width: 780px (wide enough for tables, narrow enough for readability)
- Heading scale: h1 1.8em, h2 1.4em, h3 1.2em, h4 1.05em

### Element Styling

- **Math**: KaTeX handles fonts. Display math gets `margin: 1.5em 0`, `overflow-x: auto`
- **Code blocks**: `#f6f8fa` background, `0.88em` font size, `overflow-x: auto`
- **Tables**: full width, `border-collapse`, header row bold with darker background, `overflow-x: auto` wrapper
- **Blockquotes**: left border accent, muted color
- **Sidebar**: `#f8f9fa` background, `0.85em` font size, active page highlighted

### Responsive

- Below 900px: sidebar becomes slide-over overlay, hamburger toggle button
- Print: hides sidebar and nav, full-width content

## Edge Cases

1. **Unlabeled code blocks** (688 occurrences): Often ASCII art or pseudocode. highlight.js auto-detection would misidentify. Solution: no highlighting when language tag is absent.

2. **LaTeX in tables**: Pipes `|` inside LaTeX could break table parsing. Verified: the content's table LaTeX doesn't contain bare pipes. Works out of the box.

3. **Cross-directory relative links** (`../../NOTATION.md`): The `resolvePath` function handles `..` segments correctly.

4. **Anchor-only links** (`#section-name`): Link rewriter regex only matches `.md` hrefs, so anchors are untouched. Heading IDs enable same-page anchors.

5. **CDN offline**: Degrades gracefully -- math shows raw LaTeX, code has no highlighting. Acceptable for a local tool.

## Implementation Sequence

1. **`viewer.mjs`** -- Server, manifest builder, file serving. Test with `curl`.
2. **`public/index.html`** -- SPA shell with CDN links. Verify libraries load.
3. **`public/app.js`** -- Rendering pipeline, routing, sidebar, navigation.
4. **`public/style.css`** -- Typography, layout, responsive behavior.

## Verification

1. `node viewer.mjs /home/arthur/Documents/repos/LearnML/courses/type-theory`
2. Open `http://localhost:3000`
3. Test with:
   - `lecture_02a_stlc.md` -- heavy math, tables, inference rules
   - `NOTATION.md` -- dense reference tables with LaTeX
   - `ocaml_patterns.md` -- code blocks with syntax highlighting
   - `lecture_00a_what_is_type_theory.md` -- intro page, Curry-Howard table
4. Verify: sidebar links, prev/next, internal `.md` links, anchor links, keyboard nav
5. Narrow browser window: sidebar toggle works
6. Zoom: `Ctrl+=` zooms in, `Ctrl+-` zooms out, `Ctrl+0` resets, persists across reload
