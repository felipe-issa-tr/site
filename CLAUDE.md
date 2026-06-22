# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Local development

```bash
npx serve .
# or
python -m http.server
```

Then open `http://localhost:3000` (or `http://localhost:8000`). No build step — edit HTML and refresh.

## Architecture

Plain HTML site hosted on GitHub Pages. No framework, no bundler, no dependencies.

- Every page is a self-contained `.html` file at the repo root.
- `index.html` is the home page and links to all other pages via a `<ul>` list.
- Pages share a consistent style inline (`<style>` in `<head>`) — there is no shared stylesheet.
- Each page includes a `<nav>` with a back link to `index.html`.

## Adding a new page

1. Create `your-page.html` at the repo root, following the style conventions of existing pages.
2. Add an entry inside the `<ul>` in `index.html` (before the `<!-- Add new pages here -->` comment):
   ```html
   <li>
     <a href="your-page.html">Page Title</a>
     <span>Short description</span>
   </li>
   ```
3. Push to `main` — GitHub Pages deploys automatically.
