# Kalyan Portfolio

[![GitHub repository](https://img.shields.io/badge/GitHub-kalyan870%2Fkalyan-portfolio-181717?style=flat-square&logo=github)](https://github.com/kalyan870/kalyan-portfolio) [![Primary language](https://img.shields.io/badge/Primary%20language-HTML-2563eb?style=flat-square)](https://github.com/kalyan870/kalyan-portfolio) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://kalyan-portfolio95.netlify.app/)

<p align="center"><strong>A personal portfolio for presenting Kalyan's student profile, selected work, skills, and resume.</strong></p>
**Live link:** [https://kalyan-portfolio95.netlify.app/](https://kalyan-portfolio95.netlify.app/)

<p align="center">Static web · HTML · CSS · JavaScript</p>

## Preview locally

This repository is a dependency-free static HTML concept. From the repository root, start Python's built-in web server:

```bash
python -m http.server 8000
```

Open <http://localhost:8000/>. The screenshots and architecture notes show the concept scope; planned flows are not connected backend features.

## Live preview

![Live screenshot of Kalyan Portfolio](docs/screenshots/live-preview.png)

[Open the live app →](https://kalyan-portfolio95.netlify.app/)

## Project overview

The repository contains a single-page portfolio, a profile image, and a downloadable PDF resume. The page introduces Kalyan as a third-year B.Tech CSE student and links to project and professional profiles.

## Architecture

![kalyan-portfolio architecture map](docs/images/kalyan-portfolio-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/kalyan-portfolio-architecture.svg)


```mermaid
flowchart LR
  V[Visitor] --> H[index.html]
  H --> P[profile.png]
  H --> R[resume.pdf]
  H --> L[External project and professional links]
  H --> S[Static hosting]
```

## Preview and local use

Open `index.html` in a browser or serve the repository as a static site. No build process or backend is required. The page loads icon and font resources from third-party CDNs when online.

## Publish checklist

- Keep the student year and project list current.
- Verify every external profile and project link.
- Replace the resume PDF when the source resume changes.
- Confirm that `profile.png` and `resume.pdf` remain present after deployment.

## Project structure

- `index.html` — portfolio content, page styling, and interactions
- `profile.png` — profile image
- `resume.pdf` — downloadable resume
- `.github/workflows/codeql.yml` — CodeQL workflow
- `SECURITY.md` — security reporting policy
