# Blog Feature — Implementation Plan

**Date:** 2026-04-18  
**Branch:** `feature/blog`  
**Scope:** Add blog listing page, individual post page, "Blog" nav link, and extract all styles into a shared CSS file.

---

## 1. Goals

1. A `/blog` page listing all published posts (title, date, excerpt, optional cover image).
2. A per-post reading page at `/blog/<slug>/` with full prose content and image support.
3. A "Blog" link added to the nav bar on the landing (index.html) page.
4. All styles (shared and page-specific) consolidated in one external CSS file — no more inline `<style>` blocks.

---

## 2. Current State

| Concern | Current situation |
|---|---|
| Templates | Single file: `layouts/index.html`. Fully self-contained (own `<head>`, `<body>`, inline CSS, inline JS). |
| CSS | ~400 lines of CSS embedded in a `<style>` block inside `layouts/index.html`. |
| Content | `content/` directory is empty — no Markdown files exist yet. |
| Navigation | One link: "Contact" (anchor `#contact`). |
| Hugo Pipes | Already used for images (`resources.Get`). |

---

## 3. Final File Structure

```
rkdubey/
├── assets/
│   ├── css/
│   │   └── main.css            ← NEW: all styles
│   └── RkDubey.webp            (existing)
│   └── RKSingh-Bookcover.webp  (existing)
├── content/
│   └── blog/
│       └── _index.md           ← NEW: section front matter (title, description)
├── archetypes/
│   ├── default.md              (existing, untouched)
│   └── blog.md                 ← NEW: richer front matter for blog posts
├── layouts/
│   ├── _default/
│   │   └── baseof.html         ← NEW: shared HTML shell (head, nav, footer)
│   ├── blog/
│   │   ├── list.html           ← NEW: /blog listing page
│   │   └── single.html         ← NEW: /blog/<slug>/ reading page
│   └── index.html              ← MODIFIED: stripped to only page-specific blocks
├── hugo.toml                   (existing, minor param additions)
└── CLAUDE.md                   (existing, untouched)
```

---

## 4. Subtasks

### Phase 1 — CSS File & Base Template (foundation, must go first)

**1.1 Create `/assets/css/main.css`**

Extract all CSS from `layouts/index.html` and reorganise it into sections. Hugo Pipes will process this file (`resources.Get "css/main.css" | minify | fingerprint`).

Sections inside `main.css`:

```
Section 1  — Design Tokens         (CSS custom properties, :root)
Section 2  — Base & Reset          (*, body, box-sizing, scroll-behavior)
Section 3  — Typography            (Newsreader / Manrope import, scale, headings)
Section 4  — Layout Utilities      (.container, section spacing)
Section 5  — Navigation            (.nav, .nav-brand, .nav-links, .nav-links a)
Section 6  — Footer                (.site-footer)
Section 7  — Buttons & CTAs        (.btn-primary, .btn-text, .label)
Section 8  — Homepage              (.hero, .pull-quote, .current-project, .contact)
Section 9  — Blog List Page        (.blog-header, .post-list, .post-card, .post-meta, .post-excerpt)
Section 10 — Blog Single Page      (.post-header, .post-body prose styles, .post-footer)
Section 11 — Responsive            (all @media queries consolidated at the end)
```

Design tokens to preserve exactly (from existing `index.html`):

```css
--background:          #faf9f6;
--surface-low:         #f4f4f0;
--surface-container:   #edeeea;
--on-surface:          #2f3430;
--on-surface-variant:  #5c605c;
--primary:             #546253;
--primary-dim:         #485647;
--on-primary:          #ecfce8;
--outline-variant:     #afb3ae;
--radius:              0.125rem;
```

Typography to preserve:
- Headings: `"Newsreader"`, serif, font-style italic for display headings
- Body / UI: `"Manrope"`, sans-serif
- Base font size: `16px`; line-height: `1.6`

**Blog List — new CSS additions (Section 9):**
- `.blog-header` — page-level title + description block, centred, serif heading, ~8rem padding top
- `.post-list` — vertical stack (`display: flex; flex-direction: column; gap: 2.5rem`)
- `.post-card` — minimal card: no shadows, bottom border only (`1px solid var(--outline-variant)`), padding bottom 2.5rem; hover lifts title colour to `--primary`
- `.post-card-cover` — optional full-width cover image, 16:9 ratio, `object-fit: cover`, `border-radius: var(--radius)`; sits above the text
- `.post-meta` — small caps, `"Manrope"`, `--on-surface-variant`, displays date + estimated read time
- `.post-title` — Newsreader italic, ~1.75rem, no underline, colour `--on-surface`; transitions to `--primary` on hover
- `.post-excerpt` — `"Manrope"`, `--on-surface-variant`, capped at 3 lines with `line-clamp`
- `.read-more` — text link, small, `--primary`, with a `→` arrow

**Blog Single — new CSS additions (Section 10):**
- `.post-header` — centred hero block: category label, large title (Newsreader, ~3rem, italic), date + read-time meta; max-width 48rem, centred
- `.post-featured-image` — full-bleed (or max 960px) image above the body; `border-radius: var(--radius)`; optional caption in `<figcaption>` styled in small italic
- `.post-body` — max-width 42rem, centred, `font-family: "Newsreader"`, `font-size: 1.125rem`, `line-height: 1.85`
  - `h2`, `h3`: Newsreader, italic; spacing above/below
  - `p`: margin-bottom 1.5em
  - `a`: `--primary`, underline offset 3px, hover `--primary-dim`
  - `blockquote`: left border 3px solid `--primary`, padding-left 1.5rem, italic, `--on-surface-variant`
  - `code` (inline): monospace, `--surface-container` background, small padding
  - `pre > code` (block): same background, block padding 1.25rem, overflow-x auto, `border-radius: var(--radius)`
  - `ul`, `ol`: standard list styles, indented
  - `img`: max-width 100%, height auto, border-radius, optional margin auto
  - `figure + figcaption`: small, italic, centred, `--on-surface-variant`
  - `hr`: border: none, border-top 1px solid `--outline-variant`, margin 3rem 0
- `.post-footer` — tags list, "Back to Blog" link; subtle top border

---

**1.2 Create `/layouts/_default/baseof.html`**

This is the HTML shell shared by every page. All other templates call `{{ block "main" . }}{{ end }}` to inject their content.

```
<!DOCTYPE html>
<html lang="{{ .Site.LanguageCode }}">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{ block "title" . }}{{ .Site.Title }}{{ end }}</title>
  <meta name="description" content="{{ block "description" . }}{{ .Site.Params.description }}{{ end }}">

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="... Newsreader + Manrope ..." rel="stylesheet">

  <!-- Main CSS (Hugo Pipes: minified + cache-busted) -->
  {{ $css := resources.Get "css/main.css" | minify | fingerprint }}
  <link rel="stylesheet" href="{{ $css.RelPermalink }}">

  <!-- Inline SVG favicon (same sage-green as existing) -->
  <link rel="icon" ...>
</head>
<body>
  <nav class="nav">
    <a class="nav-brand" href="/">{{ .Site.Title }}</a>
    <ul class="nav-links">
      <li><a href="/blog/">Blog</a></li>
      <li><a href="/#contact">Contact</a></li>
    </ul>
  </nav>

  <main>
    {{ block "main" . }}{{ end }}
  </main>

  <footer class="site-footer">
    <span>© {{ .Site.Title }}</span>
  </footer>
</body>
</html>
```

Key decisions:
- Nav link order: "Blog" before "Contact" (content before action).
- "Contact" keeps its anchor link `/#contact` so it still scrolls to the homepage section.
- `<main>` wraps all page content — templates fill it via the `"main"` block.
- No JS in the base template. The existing site has none; don't add any.

---

**1.3 Refactor `/layouts/index.html`**

Remove the full HTML boilerplate (doctype, head, nav, footer). Replace with the Hugo template block syntax that extends `baseof.html`. Only the homepage-specific content (hero, pull quote, current project, contact) remains.

```
{{ define "title" }}{{ .Site.Title }} — Writer & Storyteller{{ end }}

{{ define "main" }}
  <section class="hero" id="hero"> ... </section>
  <section class="pull-quote"> ... </section>
  <section class="current-project" id="current"> ... </section>
  <section class="contact" id="contact"> ... </section>
{{ end }}
```

The inline `<style>` block is deleted entirely — styles now come from `main.css`.

---

### Phase 2 — Blog Listing Page

**2.1 Create `/layouts/blog/list.html`**

Hugo automatically uses this template for the `/blog/` URL (the section's list page).

Structure:
```
{{ define "title" }}Blog — {{ .Site.Title }}{{ end }}

{{ define "main" }}
<div class="blog-header container">
  <p class="label">Writing</p>
  <h1>Blog</h1>
  <p class="blog-desc">{{ .Site.Params.blogDescription }}</p>
</div>

<div class="post-list container">
  {{ range .Pages.ByDate.Reverse }}
    <article class="post-card">
      {{ with .Params.cover }}
        <a href="{{ $.RelPermalink }}">
          {{ $img := resources.Get . }}
          {{ with $img }}
            <img class="post-card-cover" src="{{ .RelPermalink }}" alt="{{ $.Title }}">
          {{ end }}
        </a>
      {{ end }}
      <div class="post-card-body">
        <p class="post-meta">
          <time datetime="{{ .Date.Format "2006-01-02" }}">
            {{ .Date.Format "2 January 2006" }}
          </time>
          · {{ math.Round (div (countwords .Content) 200.0) }} min read
        </p>
        <h2 class="post-title">
          <a href="{{ .RelPermalink }}">{{ .Title }}</a>
        </h2>
        {{ with .Params.excerpt }}
          <p class="post-excerpt">{{ . }}</p>
        {{ else }}
          <p class="post-excerpt">{{ .Summary }}</p>
        {{ end }}
        <a class="read-more" href="{{ .RelPermalink }}">Read more →</a>
      </div>
    </article>
  {{ else }}
    <p class="no-posts">No posts yet — check back soon.</p>
  {{ end }}
</div>
{{ end }}
```

Behaviour:
- Posts sorted newest-first.
- Excerpt: uses a custom `excerpt` front matter field if set; falls back to Hugo's auto-generated `.Summary` (first 70 words).
- Cover image: optional `cover` front matter field pointing to an asset path.
- Read-time estimate: `ceil(wordCount / 200)` minutes.
- Empty state: friendly message when no posts exist yet.

---

### Phase 3 — Blog Post Single Page

**3.1 Create `/layouts/blog/single.html`**

Hugo uses this for every `/blog/<slug>/` URL.

Structure:
```
{{ define "title" }}{{ .Title }} — {{ .Site.Title }}{{ end }}
{{ define "description" }}{{ with .Params.excerpt }}{{ . }}{{ else }}{{ .Summary }}{{ end }}{{ end }}

{{ define "main" }}
<article>

  <header class="post-header container">
    {{ with .Params.category }}
      <p class="label">{{ . }}</p>
    {{ end }}
    <h1>{{ .Title }}</h1>
    <p class="post-meta">
      <time datetime="{{ .Date.Format "2006-01-02" }}">
        {{ .Date.Format "2 January 2006" }}
      </time>
      · {{ math.Round (div (countwords .Content) 200.0) }} min read
    </p>
  </header>

  {{ with .Params.cover }}
    {{ $img := resources.Get . }}
    {{ with $img }}
      <figure class="post-featured-image">
        {{ $processed := .Resize "960x webp" }}
        <img src="{{ $processed.RelPermalink }}"
             alt="{{ $.Title }}"
             width="{{ $processed.Width }}"
             height="{{ $processed.Height }}">
        {{ with $.Params.coverCaption }}
          <figcaption>{{ . }}</figcaption>
        {{ end }}
      </figure>
    {{ end }}
  {{ end }}

  <div class="post-body container">
    {{ .Content }}
  </div>

  <footer class="post-footer container">
    {{ with .Params.tags }}
      <ul class="post-tags">
        {{ range . }}<li>{{ . }}</li>{{ end }}
      </ul>
    {{ end }}
    <a class="btn-text" href="/blog/">← Back to Blog</a>
  </footer>

</article>
{{ end }}
```

Key design decisions:
- **Post header**: centred, max-width 48rem. Newsreader italic title at ~3rem.
- **Featured image**: processed to 960px WebP by Hugo Pipes (consistent with how existing images are handled). Full-width up to that limit, with optional caption.
- **Post body**: max-width 42rem, centred. Newsreader 1.125rem, 1.85 line-height — optimised for long-form reading. All Markdown output (headings, blockquotes, code, images, links) styled in Section 10 of main.css.
- **Tags**: displayed as small pill-shaped labels in the post footer.

---

### Phase 4 — Content Infrastructure

**4.1 Create `/content/blog/_index.md`**

Section index file. Hugo needs this to recognise `/blog/` as a content section with its own list page.

```toml
+++
title = "Blog"
description = "Thoughts on writing, research, and observation."
+++
```

**4.2 Create `/archetypes/blog.md`**

Richer front matter template for blog posts, replacing the bare `default.md` archetype when running `hugo new content/blog/<slug>.md`:

```toml
+++
date = '{{ .Date }}'
draft = true
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
excerpt = ''
cover = ''
coverCaption = ''
category = ''
tags = []
+++
```

Field descriptions:
| Field | Purpose |
|---|---|
| `excerpt` | Manual summary shown in the listing card and `<meta description>` |
| `cover` | Path within `/assets/` for the featured image (e.g. `"blog/my-image.jpg"`) |
| `coverCaption` | Optional caption rendered under the featured image |
| `category` | Label shown above the title in the post header |
| `tags` | List of tags shown in the post footer |

**4.3 Update `hugo.toml`**

Add `blogDescription` to `[params]` so the listing page header can pull a description dynamically:

```toml
[params]
  description = '...'            # (existing)
  blogDescription = 'Observations, research notes, and essays on writing and craft.'   # new
```

---

## 5. Implementation Order & Dependencies

```
Step 1  →  Create assets/css/main.css         (extract from index.html + add blog sections)
Step 2  →  Create layouts/_default/baseof.html (nav, head, footer — links to main.css)
Step 3  →  Refactor layouts/index.html         (extends baseof; homepage blocks only)
            ↳ Verify: `hugo server` renders homepage correctly after this step
Step 4  →  Create layouts/blog/list.html
Step 5  →  Create layouts/blog/single.html
Step 6  →  Create content/blog/_index.md
Step 7  →  Create archetypes/blog.md
Step 8  →  Update hugo.toml (blogDescription param)
            ↳ Verify: /blog/ renders empty state; create a test post; verify /blog/<slug>/
```

Steps 1–3 must be done sequentially (each step depends on the previous).  
Steps 4–8 can be done in any order once Steps 1–3 are complete and verified.

---

## 6. Design Decisions & Rationale

| Decision | Choice | Reason |
|---|---|---|
| CSS location | `/assets/css/main.css` processed via Hugo Pipes | Consistent with how images are already handled; enables minification + cache-busting via `fingerprint` |
| Base template | `layouts/_default/baseof.html` | Hugo's canonical way to share nav/footer without duplication across templates |
| Blog URL | `/blog/` (Hugo section default) | No config needed; Hugo infers section from `content/blog/` directory |
| Prose font | Newsreader (serif) for post body | Existing site already uses Newsreader for display headings; extending it to body creates reading-focused warmth |
| Cover images | Optional `cover` field → Hugo Pipes resize to 960px WebP | Consistent with existing image handling; avoids committing pre-resized assets |
| Read-time | `ceil(wordCount / 200)` | Standard estimate (200 wpm reading pace) |
| Excerpt source | `excerpt` front matter > `.Summary` auto-fallback | Gives author control; degrades gracefully when unset |
| Pagination | Not implemented in v1 | Site is new; premature to add pagination before there are enough posts to warrant it |
| Tags | Displayed in post footer only | Enough for discoverability without building out a full tag taxonomy page in v1 |

---

## 7. Out of Scope (v1)

- Tag/category taxonomy pages (`/tags/<name>/`)
- Pagination on the blog listing page
- RSS feed (Hugo generates one automatically at `/blog/index.xml` — no extra work needed)
- Comments or social sharing
- Search
- Drafts preview toggle in the UI
- Dark mode

---

## 8. Acceptance Criteria

- [ ] `hugo server` renders the homepage without visual regression
- [ ] `/blog/` renders the listing page with correct heading, "no posts" fallback when empty
- [ ] Creating a post with `hugo new content/blog/test-post.md` and running `hugo server -D` renders it in the listing
- [ ] Clicking a post card navigates to `/blog/test-post/` and renders full Markdown content
- [ ] Post body renders: headings, paragraphs, bold/italic, blockquotes, inline code, code blocks, links, images
- [ ] "Blog" link in nav is present on all pages and navigates to `/blog/`
- [ ] No inline `<style>` blocks remain in any layout file
- [ ] `assets/css/main.css` is the single source of truth for all styles
- [ ] Site builds cleanly with `hugo` (no warnings)
