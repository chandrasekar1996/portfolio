# Chandrasekar P — Portfolio

Personal portfolio of **Chandrasekar P**, a Software Engineer with 5+ years in web and mobile apps (React.js, React Native, TypeScript), now working across frontend, backend and deployment with AI-assisted development.

**Live site → [chandrasekar1996.github.io/portfolio](https://chandrasekar1996.github.io/portfolio/)** · **Résumé → [PDF](resume/Chandrasekar%20P.pdf)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/readme/preview-dark.png">
  <img alt="Portfolio hero section: bento grid with intro, live clock, stats and tech stack" src="images/readme/preview-light.png">
</picture>

## Highlights

- **Bento-grid hero**: intro, a rotating badge, a live Bengaluru clock (IST), stats, and a scrolling "daily stack" of chips
- **Light and dark themes**: follows the system setting by default, with a toggle that remembers the visitor's choice
- **Illustrated project cards**: the mockups are drawn with CSS and inline SVG, with no image files
- **Accordion experience timeline** built on native `<details>` elements, grouping each company's role progression into a single entry
- **Contact form without a backend**: it opens the visitor's email app with the message already filled in, so it works on static hosting
- **Responsive and accessible**: mobile menu, keyboard focus styles, a skip link, and `prefers-reduced-motion` support
- **Downloadable CV**: a one-page PDF linked from the nav, hero, contact card and footer
- **No build step**: plain HTML, CSS and vanilla JavaScript, with no frameworks or dependencies

## Sections

Hero · Services · Selected Work · Experience · Skills · Education & Certifications · Contact

## Tech

| | |
|---|---|
| Markup | Semantic HTML5 |
| Styling | CSS custom properties, Grid, Flexbox, `color-mix()` |
| Scripting | Vanilla JS: IntersectionObserver, `Intl.DateTimeFormat`, Clipboard API |
| Fonts | Manrope, Instrument Serif, JetBrains Mono (Google Fonts) |
| Hosting | GitHub Pages |

## Run locally

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/chandrasekar1996/portfolio.git
cd portfolio
python -m http.server 8000
# then visit http://localhost:8000
```

## Project structure

```
index.html        All page content
css/site.css      Styles and light/dark theme tokens
js/site.js        Theme toggle, menu, clock, scroll reveal, contact form
resume/           Chandrasekar P.pdf (downloadable CV)
images/           Favicons, link-preview image and README screenshots
```

## Contact

- Email: [chandrasekar1996@gmail.com](mailto:chandrasekar1996@gmail.com)
- LinkedIn: [chandrasekar-p](https://www.linkedin.com/in/chandrasekar-p-6a3136a1/)
- GitHub: [chandrasekar1996](https://github.com/chandrasekar1996)
