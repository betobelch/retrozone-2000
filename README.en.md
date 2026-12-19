<div align="center">

# RetroZone 2000 · Fictional retro game store

**A themed website for a PS2 and GameCube game store, with a neon cyberpunk look, a catalog, a game page and a CSS-only carousel.**

[![Live demo](https://img.shields.io/badge/demo-live-FF00FF?style=flat-square)](https://betobelch.github.io/retrozone-2000/)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

[🇧🇷 Português](README.md) · 🇺🇸 English

</div>

![RetroZone 2000 home page: cyan neon logo, the green headline "Reviva a era de ouro dos videogames" and an Explore Games button](docs/inicio.png)

> Study project (2025). The store is fictional and the site is in Portuguese.

## The problem

Retro game collectors look for more than a price: they want to relive the look and feel of the era. A retro game store
that looks like a generic e-commerce site does not speak to that audience. The challenge was to build a strong,
consistent visual identity across several pages using only HTML and CSS.

## The solution

A six-page website with a 2000s neon theme:

- **Home** with a hero section and featured games.
- **Games:** a PS2 and GameCube catalog with platform and rating, plus a **CSS-only featured carousel** (radio buttons and `label`, no JavaScript).
- **Game page** with cover, platform, rating, year, genre, description and extra images.
- **Consoles:** PlayStation 2 and GameCube with logos and photos.
- **Contact** and **News**, with a newsletter section.
- **Responsive layout** (the menu reflows below 768 px).
- **Neon effects** using `text-shadow`, `box-shadow` and CSS glow and *glitch* animations.

| | |
|---|---|
| ![Game catalog with search, filters and the featured carousel](docs/jogos.png) | ![Kirby Air Ride game page with cover, rating, year and genre](docs/pagina-jogo.png) |

## Tech stack

Plain HTML and CSS, with a base stylesheet (`style.css`) and one stylesheet per page in `src/style/base/`. Retro-looking
system fonts and `@keyframes` animations. No JavaScript, frameworks or build step.

## Results

- **Live demo** at [betobelch.github.io/retrozone-2000](https://betobelch.github.io/retrozone-2000/).
- **Images and links working on GitHub Pages:** the home page used `../src/...` paths, which on Pages point outside the project folder and broke the featured images and links. The 12 catalog games used a placeholder service that has shut down; they now have custom SVG covers in the same neon style.
- **A single home page:** there was a copy of `index.html` inside `src/` that could drift out of date; internal pages now link back to the root.
- **Fixed alt text** on images (some described games other than the one pictured).

## Roadmap

- Catalog search and platform filters (currently visual only) with JavaScript.
- Finish the News and Contact pages.
- A dedicated page per game (the game page is currently a single template).

## Running locally

Open `index.html` in a browser. No dependencies.

## Project structure

```
index.html              home page
src/
  pages/                games, game page, consoles, news and contact
  style/style.css       base styles and neon theme
  style/base/           per-page styles
  img/                  consoles, logos, discs and covers (capas/)
docs/                   screenshots
```

## License

Code released under the [MIT License](LICENSE). Game and console names, logos and images belong to their respective
companies (Sony, Nintendo and others) and appear here for study purposes only.

---

<div align="center">

Made by **Roberto Belchior** · [Bit & Traço](https://any.bittracos.workers.dev)

</div>
