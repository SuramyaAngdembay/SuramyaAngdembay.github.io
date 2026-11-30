# Suramya Angdembay — personal site

Static GitHub Pages site, one page in the usual CS-academic layout: bio and links, News, Papers, Research.
`index.html` + `styles.css`, no JavaScript and no external libraries. `research.html` redirects to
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
