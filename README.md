# Rostik Barber — Wrocław

Landing page for Rostik, a mobile barber based in Wrocław. Static HTML/CSS/JS site with trilingual support (PL / EN / UA).

## Project structure

```
rostik/
├── index.html              # Main page
├── css/
│   └── styles.css          # All styles
├── js/
│   ├── i18n.js             # Translation strings + setLang()
│   └── main.js             # Scroll, mobile menu, reveal animations
├── assets/
│   └── images/             # Drop photos here (e.g. rostik.jpg)
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Pages auto-deploy
```

## Local development

Open `index.html` directly in a browser, or use any static server:

```bash
npx serve .
# or
python3 -m http.server
```

## Adding the hero photo

Replace the placeholder in `index.html` with:

```html
<img src="assets/images/rostik.jpg" class="hero-photo" alt="Rostik">
```

## Content to update before launch

- Phone number: search for `+48XXXXXXXXX` and replace with the real number
- Instagram handle: search for `TWOJ_INSTAGRAM` and replace with the real handle
- Gallery: swap `gallery-ph` placeholders with real `<img>` tags

## Deployment

The site auto-deploys to GitHub Pages on every push to `main`.
Live URL: `https://monsy99.github.io/rostik_barber/`
