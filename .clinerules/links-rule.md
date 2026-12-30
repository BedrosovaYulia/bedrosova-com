# Links Rule: Document-relative Paths (NOT root-relative)

## Why
The site is a flat static site: all pages (`index.html`, `mvp-xray.html`) and the `assets/` folder live in the repository root. The user previews it locally by opening the HTML files directly (`file://` / VS Code preview). Root-relative paths such as `/assets/style.css` or `/mvp-xray.html` resolve to the filesystem root under `file://` and break all styles, images and links locally — so they are FORBIDDEN.

## Rules
- Every internal link, asset reference and navigation target MUST be a **document-relative path** (no leading `/`), and MUST work both locally via `file://` and on GitHub Pages.
  - Correct: `mvp-xray.html`, `assets/style.css`, `assets/hero-portrait-temporary.png`, `index.html#services`
  - Wrong: `/mvp-xray.html`, `/assets/style.css`, `assets/...` with leading slash, `https://bedrosova.com/#services`
- Same-page anchors stay plain hash links: `#home`, `#contact`, `#services` (on the page that owns the section).
- Links to a section of another page use that file plus the hash: `index.html#services`, `index.html#about`, `index.html#home`.
- Static assets (`<link rel="stylesheet">`, `<img src>`, future scripts/fonts) use relative paths: `assets/style.css`, `assets/hero-portrait-temporary.png`.
- Absolute URLs remain only where unavoidable:
  - meta/link tags that require full URLs: `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, `hreflang` alternates;
  - external destinations (`https://t.me/BedrosovaYulia`, `mailto:...`).
- After any edit, verify locally that the page loads its CSS, images and links (open via `file://` or `python3 -m http.server` from the repo root) before finishing.

