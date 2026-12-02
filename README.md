# jayveepvalenzuela.github.io

My portfolio website built with Jekyll.

[![Website](https://img.shields.io/website?url=https%3A%2F%2Fjayveepvalenzuela.github.io&label=site)](https://jayveepvalenzuela.github.io)
[![Version](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjayveepvalenzuela%2Fjayveepvalenzuela.github.io%2Fmain%2F_config.yml&query=%24.version&label=version)](_config.yml)
[![pages-build-deployment](https://github.com/jayveepvalenzuela/jayveepvalenzuela.github.io/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/jayveepvalenzuela/jayveepvalenzuela.github.io/actions/workflows/pages/pages-build-deployment)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

## Getting Started

### Prerequisites

- [Ruby](https://www.ruby-lang.org/en/downloads/) (with Bundler: `gem install bundler`)

### Install & Run

```sh
bundle install
bundle exec jekyll serve
```
Site will be available at `http://localhost:4000`. See the [Jekyll docs](https://jekyllrb.com/docs/) for more.

### Build JavaScript

Edit `src/js/main.js`, then build the minified copy into `assets/js/`:

```sh
npm install
npm run build
```

## Project Structure

```
.
├── _config.yml        # Jekyll config and site version
├── _data/
│   └── bio.json       # Site content (about, experience, projects, skills)
├── _layouts/
│   ├── compress.html  # HTML minifier layout
│   └── default.html   # Main page layout
├── _sass/             # Stylesheets (base.scss, main.scss)
├── assets/
│   ├── fonts/         # Cabinet Grotesk and Satoshi variable fonts
│   ├── img/           # Avatar, OG image, project previews (AVIF/WebP)
│   └── js/            # GSAP libraries and built main.js
├── src/js/main.js     # JavaScript source (excluded from the Jekyll build)
├── index.html         # Home page
├── biome.json         # Biome lint/format config
├── package.json       # esbuild and Biome dev dependencies
├── Gemfile            # Ruby/Jekyll dependencies
└── *.png, *.ico, site.webmanifest, browserconfig.xml  # Favicons and app icons
```

## License

This project is licensed under the [MIT License](https://github.com/jayveepvalenzuela/jayveepvalenzuela.github.io/blob/main/LICENSE).
