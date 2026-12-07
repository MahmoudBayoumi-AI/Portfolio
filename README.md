# Portfolio site

Source for [mahmoud-ai.is-a.dev](https://mahmoud-ai.is-a.dev), my data science portfolio.

## What is in it

- `index.html` the page: hero, about, education, experience, skills, six projects, services, contact
- `style.css` all styling, no framework
- `script.js` scroll reveals, the stat counters, the project cards and the contact form
- `translations.js` the Arabic and English strings; the language toggle swaps them and flips the page to RTL
- `assets/` images
- `CNAME` the custom domain for GitHub Pages

## Run it locally

    python -m http.server

Then open http://localhost:8000.

## Deploy

Push to the default branch. GitHub Pages serves the repository root, and `CNAME` points it at mahmoud-ai.is-a.dev.

## Stack

HTML, CSS, vanilla JavaScript, GitHub Pages
