# OptiBrain — project preview page

A minimal static project page (plain HTML/CSS, no build step) previewing an ongoing
research project on autonomous, self-improving agents for optical lens design.

This page intentionally sticks to a high-level, non-identifying description — no
author names, code links, or benchmark numbers. Update the content as the project
matures and more can be shared publicly.

## Structure

```
index.html        page content
style.css         styling
assets/           images used on the page
```

## Local preview

Just open `index.html` in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Publishing to GitHub Pages

In the repo settings, enable **GitHub Pages** for the `main` branch (root). The site
will then be live at `https://<username>.github.io/<repo>/`.
