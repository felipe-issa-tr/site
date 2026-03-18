# Site

A GitHub Pages site serving as a central hub for pages and projects.

## Pages

| Page | Description |
|------|-------------|
| [index.html](index.html) | Home — links to all sub-pages |
| [about.html](about.html) | About this site |

## Adding a new page

1. Create `your-page.html` at the repo root.
2. Add an entry to the `<ul>` in `index.html`:
   ```html
   <li>
     <a href="your-page.html">Page Title</a>
     <span>Short description</span>
   </li>
   ```
3. Commit and push — GitHub Pages will deploy automatically.

## Local development

Open `index.html` directly in a browser, or serve locally:

```bash
npx serve .
# or
python -m http.server
```
