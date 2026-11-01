# Christophe Malet's Portfolio

Multi-page website presenting my background, projects and skills. Epitech (pre-MSc) "Portfolio" project.

**Live site:** https://chris97421.github.io/portfolio/

## Concept

"From care to code": a nurse retraining as a developer and data professional. The visual thread is an electrocardiogram that draws itself, then turns into `</>`.

## Pages

| Page | Content |
|---|---|
| `index.html` | Home: photo, tagline, key figures, introduction |
| `projets.html` | Project sheets: context and goal, skills, links |
| `parcours.html` | Background, what I learned this year, experience outside school projects, skills |
| `contact.html` | Contact details, CV download (PDF), contact form |

## Technologies

- Semantic HTML5
- CSS3 (variables, grid, flexbox, animations, responsive)
- Vanilla JavaScript (contact form sent with `fetch`, no page reload)
- [Formspree](https://formspree.io) to receive the form messages by e-mail (the site has no backend)
- Animated SVG (SMIL) for the ECG
- No framework, preprocessor or library: plain HTML, CSS and JS

## Structure

```
portfolio/
├── index.html
├── projets.html
├── parcours.html
├── contact.html
├── css/style.css
├── js/script.js
├── img/                 photo and project images
├── cv/CV_Christophe-Malet.pdf
└── README.md
```

## Run the site locally

```bash
cd portfolio
python3 -m http.server 5500
```

Then open http://127.0.0.1:5500 (or use the Live Server extension in VS Code).

## How it is built

- One stylesheet (`css/style.css`) shared by the four pages; colors are CSS variables defined in `:root`.
- The same header (menu) and footer are repeated on every page, with `aria-current="page"` on the current link.
- `js/script.js` is only loaded by `contact.html`: it sends the form to Formspree and shows a success or error message.
- Cache busting: the stylesheet link carries a version (`style.css?v=N`), increased after each CSS change.

## Deployment

The site is published with **GitHub Pages** from the `main` branch. Every `git push` to `main` automatically triggers the "pages build and deployment" workflow (GitHub Actions) and puts the new version online, with no manual step. The site is static, so nothing has to be built.

```bash
git add .
git commit -m "Update portfolio"
git push
```

## Accessibility

- Identical navigation on every page, current page marked (`aria-current`)
- Consistent heading structure, `alt` attributes on images
- Form fields linked to their labels
- Responsive site (one-column layout on mobile)
- Decorative elements (ECG, pulse dot) hidden from screen readers with `aria-hidden`
- `prefers-reduced-motion` respected for CSS animations (the SVG animation is not yet covered: known limitation)

## Credits

- Fonts: [Inter](https://rsms.me/inter/) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/), via Google Fonts, SIL Open Font License
- Photo: personal portrait
- ECG animation: SVG created for this site

## Contact

christophe.malet@epitech.eu · [GitHub](https://github.com/Chris97421) · [LinkedIn](https://www.linkedin.com/in/christophe-malet-0925a1145/)
