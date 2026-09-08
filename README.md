# Pratham's Portfolio — KGTS Tech Team Application

A single-page personal introduction site, built as part of my application to the **Tech Team of KGTS** (IIT Kharagpur's games & math puzzles society).

## About

This site is a quick, scannable introduction to who I am — my background, why I want to join the Tech Team, my chess obsession, and a few other things that round out the picture. It's designed to feel like a clean, formal CV rather than a typical flashy portfolio.

## Preview

> Add a screenshot or GIF here once deployed, e.g.
> `![Preview](preview.png)`

## Sections

- **Introduction** — who I am, background, skills, and projects
- **Why the Tech Team** — what pulled me in and what I hope to contribute
- **Chess & Games** — my 200-day chess streak, how I got into it, and other games I enjoy
- **Beyond the Board** — hobbies and things I'm currently working on
- **Off the Board** — small facts, quotes, and quirks

## Tech Stack

- **HTML5** — page structure and content
- **CSS3** — custom styling, no frameworks (Flexbox + CSS Grid for layout)
- **Google Fonts** — [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) for headings, [Inter](https://fonts.google.com/specimen/Inter) for body text
- No JavaScript frameworks, no build step — just open and go

## Project Structure

```
.
├── index.html      # Page content and structure
├── style.css       # All styling (colors, layout, typography, responsiveness)
└── README.md       # This file
```

## Running Locally

No build tools or dependencies needed.

1. Clone or download this repository
2. Open `index.html` directly in any browser

   ```bash
   git clone https://github.com/prathamarora10/patty-portfolio.git
   cd patty-portfolio
   open index.html   # or double-click the file
   ```

That's it — `index.html` and `style.css` just need to sit in the same folder.

## Deploying

Since it's a static site, it can be hosted for free on:

- **GitHub Pages** — push to a repo, enable Pages in Settings → Pages, select the `main` branch
- **Netlify / Vercel** — drag and drop the folder or connect the repo

## Customization Notes

- Colors (navy + gold theme) are defined as CSS variables at the top of `style.css` under `:root` — change them there to re-theme the whole site
- The photo placeholder in the sidebar (`.photo-slot`) is ready for an actual image — swap the placeholder `<div>` for an `<img>` tag once a photo is available
- Fonts are loaded via Google Fonts `<link>` tags in `index.html`'s `<head>`

## Contact

- **Email:** swedish.pratham@gmail.com
- **Phone:** +91 73398 13779

---

Built with ❤️ for the KGTS Tech Team application.
