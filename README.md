# Portfolio Page: Style It with CSS (Week 2)

A responsive personal portfolio page for **Jeevanandh B**, a frontend-focused Computer Science undergraduate. This is the Week 2 assignment: take a plain HTML page and style it with an external CSS file so it looks good on a laptop and on a phone.

## Preview

| Desktop (1366 px) | iPhone SE (375 px) | iPhone 14 Pro Max (430 px) |
|---|---|---|
| ![Desktop](screenshots/desktop-1366-top.png) | ![iPhone SE](screenshots/iphone-se-375-top.png) | ![iPhone 14 Pro Max](screenshots/iphone-14-pro-max-430-top.png) |

**Project cards: side by side on laptop, stacked on phone**

![Cards on desktop](screenshots/desktop-1366-projects-side-by-side.png)

| iPhone SE | iPhone 14 Pro Max |
|---|---|
| ![Cards stacked on iPhone SE](screenshots/iphone-se-375-cards-stacked.png) | ![Cards stacked on iPhone 14 Pro Max](screenshots/iphone-14-pro-max-430-cards-stacked.png) |

Full-page screenshots are in the [`screenshots/`](screenshots) folder.

## What was done

- **Colour scheme:** navy, teal and amber, defined once as CSS variables in `:root`
- **Google Fonts:** Poppins for headings, Inter for body text
- **Spacing:** consistent section padding, container width, grid gaps and line height
- **Hover effects:** buttons (lift and colour change), nav links (underline), project cards (lift and shadow), skill tags
- **Layout:** CSS Grid places the project cards side by side on a laptop
- **Responsive:** a media query (`max-width: 768px`) stacks the cards one below the other on phones, and a second one (`max-width: 600px`) tidies the header and makes buttons full width
- **Accessibility:** semantic HTML, visible focus outlines, `prefers-reduced-motion` support

## Testing

Checked in Chromium mobile device emulation (the engine behind Chrome DevTools device mode) at 375 x 667 (iPhone SE) and 430 x 932 (iPhone 14 Pro Max), plus 320 px wide. No horizontal scrolling at any size.

Problems found and fixed:

| Problem | Fix |
|---|---|
| Hero heading left a single "I" alone on a line | Wider `max-width` and `text-wrap: balance` |
| Hero heading touched the paragraph below | Added bottom margin |
| Contact subtitle hard to read on navy | Lighter text colour |
| Education cards sat right under their heading | Added top margin |

## Project structure

```
.
├── index.html
├── style.css
├── screenshots/
├── Week2_Style_It_with_CSS.docx   # submission report
├── Week2_Style_It_with_CSS.pdf
└── README.md
```

## Run locally

No build step. Download or clone the repo and open `index.html` in a browser (internet needed for Google Fonts).

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
open index.html   # or double-click the file
```

## Tech

HTML5, CSS3 (Grid, Flexbox, custom properties, media queries), Google Fonts

## Author

**Jeevanandh B** · jeevabalu2005@gmail.com · Dharmapuri, Tamil Nadu, India
