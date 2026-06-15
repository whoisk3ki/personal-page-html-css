# Personal Page

A personal portfolio page built with pure HTML & CSS. Deployed on [Netlify](https://www.netlify.com/).

## Features

- **About** — short bio and interests
- **Experience** — education and academic timeline with skill tags
- **Projects** — showcase cards with screenshots and links
- Sticky sidebar navigation on desktop
- Responsive layout (mobile → tablet → desktop)
- Smooth scroll and scroll-to-top button
- Social links (GitHub, Facebook, Email, Phone)

## Tech Stack

- HTML5 & CSS3 (no frameworks, no JavaScript)
- [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts
- [Font Awesome 7](https://fontawesome.com/) for icons

## File Structure

```
personal-page-htmlcss/
├── index.html       # All page content and structure
├── style.css        # Styles, theming, and responsive layout
└── public/
    ├── rmi.png          # Screenshot for RMI project card
    └── prototype.webp   # Screenshot for PHISMETS prototype card
```

## Layout

The page uses CSS Grid with three breakpoints:

| Breakpoint         | Layout                                                                  |
| ------------------ | ----------------------------------------------------------------------- |
| Mobile (< 640px)   | Single column, stacked cards                                            |
| Tablet (≥ 640px)   | Project cards split into 3 columns                                      |
| Desktop (≥ 1024px) | Two-column — sticky header on the left, scrollable content on the right |

## Running Locally

No build step needed — just open `index.html` in a browser.

```bash
# Quick option with Python
python -m http.server 3000
```

Then visit `http://localhost:3000`.

> **Note:** Images reference `/public/...` as an absolute path, so serving from the project root (as above) is recommended over opening the file directly.

## Screenshot

![screenshot](/public/screenshot.png)

## Link

[page-link](https://whoisk3ki-personal-page-html-css.netlify.app/)
