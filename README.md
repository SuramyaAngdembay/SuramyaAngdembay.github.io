# Suramya Angdembay — personal site

Static GitHub Pages site, one page: intro card (bio, links, photo), News, Papers, Research, Contact. Visual style
from the October 2026 design (Lato + serif headings, `styles.css`); no JavaScript. `research.html` redirects to
`index.html#research` so old links keep working.

## Local preview

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

GitHub Pages publishes the root of `main`.

The CV link points to `assets/suramya-angdembay-cv.pdf` (built from `career-suramya/cv/cv.tex`; copy the new `cv.pdf`
here whenever the CV changes). The older `assets/suramya-angdembay-resume.pdf` is kept for existing links.
