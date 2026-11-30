# SIMKO — Personal DevSecOps Website

Personal website and digital command center of Szymon Scherb (aka SIMKO), a DevSecOps engineer. A static site with a hacker/terminal aesthetic (black + green), built with Jekyll — which GitHub Pages runs natively, so there is no build pipeline to maintain.

Live: <https://s-i-m-k-o.github.io/>

## Features

- **Static & lightweight** — HTML + CSS, no frontend framework, no JavaScript.
- **Hacker style** — monospace font, green-on-black, ASCII dividers and trees, CRT scanline overlay, blinking terminal cursor.
- **Mobile readable** — responsive layout so the site stays readable on phones.
- **Single source of truth** — header, nav, footer and `<head>` live in one layout. Project lists on Home and Projects are generated from the project pages' front matter.
- **SEO / sharing ready** — `jekyll-seo-tag` generates title, description, canonical and Open Graph / Twitter tags; `jekyll-sitemap` generates `sitemap.xml`.
- **Custom 404** — `404.html` with a geeky "SEGMENTATION FAULT" message; works on nested URLs too (root-relative asset paths).
- **CI** — every push builds the site and runs `html-proofer` (images, internal links).

## Project structure

```
.
├── _config.yml                    # Site settings, plugins, front matter defaults
├── _layouts/
│   ├── default.html               # <head>, header, intro block (h1), footer
│   └── project.html               # Project card: status tree, repo + back buttons
├── _includes/
│   ├── header.html                # Logo + nav (active link derived from `nav`)
│   └── project-list.html          # Generated project list (running first, then newest)
├── index.html                     # Home
├── resume.html                    # Resume
├── projects.html                  # Projects overview
├── contact.html                   # Contact
├── 404.html                       # Custom 404 page
├── projects/                      # One HTML file per project
├── robots.txt                     # Crawler rules (points to the generated sitemap)
├── style.css                      # Global stylesheet
├── img/                           # logo.svg, simko-logo-og.jpg (simko-logo.png = source, not deployed)
├── Gemfile                        # github-pages + html-proofer (local preview / CI)
├── compose.yaml                   # Local preview via Docker
└── .github/workflows/check.yml    # Build + html-proofer
```

## Running locally

With Docker (no local Ruby needed):

```bash
docker compose up
```

Then open <http://localhost:4000>. The page reloads automatically when you save a file.

With a local Ruby 3.x instead: `bundle install && bundle exec jekyll serve --livereload`.

To run the same check as CI:

```bash
docker compose run --rm site sh -c "bundle exec jekyll build && bundle exec htmlproofer ./_site --disable-external --ignore-urls '/localhost/'"
```

> The site URL is set once in `_config.yml` (`url: https://s-i-m-k-o.github.io`). If you move to a custom domain, change it there (and in `robots.txt`).

## Page front matter

Every page starts with YAML front matter. The layout renders the intro section from it:

| Key             | Used for                                                                 |
|-----------------|--------------------------------------------------------------------------|
| `title`         | Browser tab / search result title (`<title> \| SIMKO`), default `<h1>`   |
| `description`   | Meta + Open Graph description                                            |
| `heading`       | `<h1>` text, if it should differ from `title`                            |
| `intro`         | HTML shown under the `<h1>`                                              |
| `prompt`        | Optional yellow `$ command` line above the `<h1>`                        |
| `nav`           | Which nav item is highlighted (`home`, `resume`, `projects`, `contact`)  |
| `no_typewriter` | `true` disables the typing animation on the `<h1>`                       |

## Adding a new project

Create **one file** in `projects/`, e.g. `projects/my-thing.html`:

```html
---
title: My Thing
description: One-line summary - project write-up by SIMKO.
status: DONE            # RUNNING projects are listed first
started: 2026-12-01     # shown as "DEC 2026" in lists, used for sorting
last_modified_at: 2026-12-01   # optional, "LAST UPDATE" + sitemap lastmod
repo: https://github.com/S-I-M-K-O/my-thing   # optional, adds [ OPEN REPO ]
intro: |
  <p>Short tagline.</p>
---
<h3>[+] Short summary:</h3>
<p>...</p>
```

Optional: `list_title` (name in project lists), `card_title` (card `<h2>`), `heading` (`<h1>`).
It appears automatically on Projects, on Home (latest 3) and in the sitemap.

## Coding conventions

- Styling lives exclusively in `style.css`; do not add inline styles or `<style>` blocks.
- Use the existing classes: `.button`, `.row`, `.row.end`, `.project-list`, `.project-item`, `.project-card`, `.ascii-divider`, `.prompt`, `.ok`, `.tree`.
- Use root-relative links through `relative_url`, e.g. `{{ '/resume.html' | relative_url }}`, never `../` paths.
- No `<br>` for vertical spacing — paragraphs and headings carry their own margins.
- ASCII trees are `<ul class="tree">`; the branches are drawn by CSS so screen readers read a clean list. `li.label` renders `│TEXT`, `li.gap` an empty `│`, `li.d2`/`li.d3` deeper branches; the last item becomes `└─` automatically.
- Exactly one `<h1>` per page (rendered by the layout); use `<h2>`/`<h3>` inside the content.
- Keep text content in the tone of the site: short, technical, slightly geeky.

## Feedback

Found a typo or a broken link? Open an issue in this repository or get in touch via the [contact page](https://s-i-m-k-o.github.io/contact.html).

## License

Code and content &copy; 2026 SIMKO. All rights reserved.
