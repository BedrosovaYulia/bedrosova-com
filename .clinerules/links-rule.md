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

## Hard prohibitions (never do these)
- NEVER rewrite paths to a root-relative form (`/assets/...`, `/mvp-xray.html`, `/#services`) — even if a request literally says "relative to the site root" or "from the root". If the user asks for that, apply the flat-file equivalent and explain that `file://` local preview breaks with a leading slash.
- NEVER point internal navigation at the production domain (`https://bedrosova.com/...`) when a relative path exists; the local copy must stay navigable between pages.
- NEVER introduce a `<base href="/">` tag or absolute `file:///...` paths to "fix" links.
- NEVER replace a working relative path with an absolute URL as part of an unrelated refactor.

## Mandatory verification after touching ANY link, asset or navigation (both pages)
Run these checks before committing, from the repository root:
1. No root-relative links left (must print nothing):
   `grep -nE '(href|src)="/[^"]*"' index.html mvp-xray.html`
2. Every relative target exists on disk (must print only `OK`):
   `python3 -c "import re,os;[print(f,m,'OK' if os.path.exists(m.split('#')[0]) else 'MISSING') for f in ['index.html','mvp-xray.html'] for m in re.findall(r'(?:href|src)=\"([^\"]+)\"',open(f).read()) if not m.startswith(('http','mailto:','#','//'))]"`
3. Both pages are actually reachable via `file://` semantics: relative paths only (no leading `/`), CSS `<link>` and `<img src>` resolve inside the repo.
4. Open the page locally (`file:///.../index.html` and `file:///.../mvp-xray.html`) or serve with `python3 -m http.server` and confirm the stylesheet, portrait image and all nav/submenu/footer links work.

## Incident history
- Previously the internal links and assets were converted to root-relative paths (`/mvp-xray.html`, `/assets/style.css`, `/#services`). Result: in the local `file://` preview the site lost all styles, images and links. Reverted to document-relative paths. Do not repeat this mistake — always keep the flat-file relative form verified by the checklist above.


