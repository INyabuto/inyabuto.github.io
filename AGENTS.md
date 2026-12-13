# Repository Instructions — inyabuto.github.io

## Overview
Personal Jekyll static site and technical blog hosted on GitHub Pages (`https://inyabuto.github.io/`), built from the `main` branch using GitHub Pages' standard branch builder (no custom GitHub Actions workflow).

## Architecture & Key Constraints
- **No external theme gem (`minima` was intentionally removed):** Do NOT add `theme: minima` to `_config.yml`, do NOT add `gem "minima"` to `Gemfile`, and do NOT use `@import "minima..."` in `assets/main.scss`.
- **Standalone layout shell:** `_layouts/default.html` is the root HTML wrapper (`<html>`, `<head>` with `{% seo %}` and `{% feed_meta %}`, and `/assets/main.css`).
- **Layout inheritance:** Every page and layout (`_layouts/home.html`, `_layouts/page.html`, `_layouts/post.html`, `404.html`) MUST inherit from `layout: default` (never `layout: base`).
- **Self-contained styling:** All CSS lives in `assets/main.scss` (must keep `---` YAML front matter on lines 1–2 so Jekyll compiles it to `/assets/main.css`).
- **Ruby / Bundler environment:** `Gemfile` uses `gem "github-pages", group: :jekyll_plugins` so local builds match GitHub Pages' runtime. Do NOT add a separate `gem "jekyll"` constraint that conflicts with `github-pages`.

## Directory & Navigation Structure
- `_layouts/`: `default.html`, `home.html`, `page.html`, `post.html`
- Top-level pages: `about.markdown` (or `about.md`), `archive.md`, `categories.md`, `contact.md` (or `contacts.md`), `404.html`
- Footer navigation in `_layouts/home.html` links to `/archive/`, `/categories/`, `/about/`, and `/contact/` separated by `&middot;`.
- Posts live in `_posts/` using `YYYY-MM-DD-slug.md` naming and `layout: post`.

## Local Development & Verification Commands
- Start local preview server:
  ```bash
  bundle exec jekyll serve --livereload