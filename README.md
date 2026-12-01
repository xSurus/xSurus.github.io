# schlieper.ch

Source for [schlieper.ch](https://www.schlieper.ch), built with [Hugo](https://gohugo.io/) (`0.170.1`) using custom zero-theme templates and deployed to GitHub Pages via `.github/workflows/gh-pages.yml`.

## Local Development

```bash
hugo server -D
```

## Content Structure

- `content/_index.md`: Homepage bio and current research focus
- `data/projects.yaml`: Selected research, open-source contributions, and engineering projects
- `data/experience.yaml`: Industry experience and ETH Zurich education
- `content/writing/`: Technical notes (rendered automatically on the homepage when non-empty)
- `static/cv.pdf` and `static/cv-swe.pdf`: Canonical ATS-verified A4 CV PDFs (ML Research and SWE/ML Systems)
