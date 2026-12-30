# Root-relative Links Rule

- Every internal link, asset reference and navigation target added to the site MUST use a **root-relative path** (beginning with `/`), never a path relative to the current HTML file and never a hard-coded absolute domain URL.
  - Correct: `/mvp-xray.html`, `/assets/style.css`, `/assets/hero-portrait-temporary.png`, `/#services`, `/#home`
  - Incorrect: `mvp-xray.html`, `index.html#services`, `assets/style.css`, `https://bedrosova.com/#services`
- The site is served from the domain root (`bedrosova.com` via GitHub Pages + `CNAME`), so `/` always points to `index.html`.
- Same-page anchors (`#home`, `#contact`, `#services` on the page that owns the section) stay as plain hash links without a leading path: `#contact`.
- Links to a section of another page use the root form of that page plus the hash: `/#services`, `/#about`, `/#home`.
- Absolute URLs remain only where the web standard requires a full URL:
  - `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, `hreflang` alternates and other meta content;
  - external destinations (`https://t.me/BedrosovaYulia`, `mailto:...`).
- Static assets (`<link rel="stylesheet">`, `<img src>`, future scripts/fonts) also use root-relative paths: `/assets/style.css`, `/assets/hero-portrait-temporary.png`.
- When editing existing links, convert any remaining relative paths (`index.html#...`, `assets/...`, `mvp-xray.html`) to their root-relative equivalents in the same pass.
