# Omar Salah — Portfolio

Personal portfolio website of **Omar Salah**, Front-End Developer (React / JavaScript). Dark, RTL (Arabic) single-page site with a hero, about, skills, services, projects showcase, journey timeline and contact section.

## Preview

![Omar Salah portfolio — projects section](preview.png)

## Live

- **Portfolio page:** https://www.workbuddy.ai/space/d/21f1MF2DPXXvagylgjLcST
- **Run locally:** open `index.html` in any browser — no build step, no dependencies.

## Projects featured

| Project | Type | Live page | Code |
|---|---|---|---|
| حور الشام | Landing page · HTML / CSS / JS | https://omarsalah5197-alt.github.io/hawr-alsham/ | [hawr-alsham](https://github.com/omarsalah5197-alt/hawr-alsham) |
| Banking Management System | Web app · Flask + MySQL | https://omarsalah5197-alt.github.io/Banking-Management-System/ | [Banking-Management-System](https://github.com/omarsalah5197-alt/Banking-Management-System) |
| Smart AI Library | Web app · Flask + SQLite | https://omarsalah5197-alt.github.io/Smart-AI-Library/ | [Smart-AI-Library](https://github.com/omarsalah5197-alt/Smart-AI-Library) |
| زار | Landing page · Next.js / Tailwind | https://omarsalah5197-alt.github.io/zar-stain-remover-website/ | [zar-stain-remover](https://github.com/omarsalah5197-alt/zar-stain-remover) |

## Projects section

The projects section is a set of alternating showcase rows. Each row has:

- a browser-frame mockup with a real screenshot of the project (`assets/`),
- a category pill, title, short description, tech tags,
- a **«شوف الصفحة لايف»** button linking to the live page and a GitHub icon button,
- filter pills (الكل / صفحات هبوط / تطبيقات ويب) that show/hide rows by `data-cat`.

To add a new project, copy one `<article class="showcase" data-cat="...">` block in `index.html`, change its accent colors via the inline `--accent` / `--accent2` variables, text, links and screenshot.

## Structure

```text
omar-salah-portfolio/
├── index.html      # the whole site (HTML + CSS + JS)
├── assets/         # project screenshots used in the projects showcase
├── preview.png     # screenshot of the projects section
└── README.md
```

## Tech

HTML5 · CSS3 (Grid / Flexbox / custom properties / `color-mix`) · Vanilla JavaScript · RTL · Responsive
