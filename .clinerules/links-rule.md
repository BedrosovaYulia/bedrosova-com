# Links & Asset Paths: Document-Relative Only

## Core Rule
- All internal links, navigation targets, and static asset paths (`href`, `src`) MUST be **document-relative** (no leading `/`) so the site works identically via local `file://` preview and static hosting (GitHub Pages, Netlify, etc.).
  - **Correct:** `about.html`, `assets/style.css`, `../assets/logo.svg`, `index.html#services`
  - **Wrong:** `/about.html`, `/assets/style.css`, `/#services`, `https://example.com`
- **Same-page anchors:** Use plain hash links (`#contact`, `#top`).
- **Cross-page anchors:** Use the target filename + hash (`index.html#services`).
- **Absolute URLs (`https://...`):** Allowed ONLY for external destinations (`mailto:`, social links) and SEO/social meta tags that strictly require full URLs (`canonical`, `og:url`, `og:image`, `twitter:image`, `hreflang`).

## Hard Prohibitions
- **NEVER** use root-relative paths starting with `/` for internal files or assets, even if a prompt says "from the root" (leading `/` resolves to the OS filesystem root under `file://` and breaks everything).
- **NEVER** hardcode the production domain into internal links or asset paths.
- **NEVER** add `<base href="/">` or absolute local `file:///...` paths.

## Pre-Commit Verification
After modifying any link or asset path in HTML/CSS files, run this check from the repo root:
1. Ensure zero root-relative paths exist across all HTML files (must return empty output):
   `grep -rnE '(href|src)="/[^/]' . --include="*.html"`
2. Verify all referenced local files (`css`, `js`, images, `.html` pages) actually exist on disk at their relative paths before committing.
