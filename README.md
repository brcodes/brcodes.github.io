<div align="center">

# Bryce Rogers · Portfolio

**A tested, single-page portfolio where every project card is just a Markdown file.**

[![Deploy](https://github.com/brcodes/brcodes.github.io/actions/workflows/pages.yml/badge.svg)](https://github.com/brcodes/brcodes.github.io/actions/workflows/pages.yml)
![Jekyll 4.3](https://img.shields.io/badge/Jekyll-4.3-CC0000?logo=jekyll&logoColor=white)
![Bootstrap 3](https://img.shields.io/badge/Bootstrap-3-7952B3?logo=bootstrap&logoColor=white)
[![MIT license](https://img.shields.io/badge/license-MIT-18bc9c)](LICENCE)

### [View the live site →](https://brcodes.github.io)

<a href="https://brcodes.github.io"><img src="docs/readme/screenshot.jpg" alt="The portfolio on desktop and mobile, with a project pop-up open" width="100%"></a>

</div>

I'm a biological data scientist who also builds for the web. This site began as the [Freelancer Jekyll theme](https://github.com/jeromelachaud/freelancer-theme), and I reworked its cards, pop-ups, navigation, and build into what you see here.

## Features

**What I added**

- **Cards programmed from front matter.** One file sets a card's order, title, thumbnail, crop, and background, plus everything in its pop-up (modal).
- **Cycling pictures in modals.** List several images and choose `slideshow` (advances every 5 seconds) or `click-through` (arrows and dots).
- **Readable card titles.** Titles stay visible over any thumbnail, with a soft halo you can tune per card.
- **Smoother navigation.** The navbar shrinks on scroll, jumps land flush with each section, and the highlighted link stays in sync.
- **Finer responsive control.** [Eight documented layout modes](docs/code/sizes.md) run from small phones to large desktops.
- **Lighter pages.** Images below the fold load lazily, scripts are deferred, and inline SVGs replace Font Awesome.
- **Tests before every deploy.** [45 regression tests](docs/code/tests.md) and a link check must pass before GitHub Actions publishes.

**What comes with the theme**

- Responsive one-page layout with a project grid, modals, bio, contact, and footer
- Site-wide text, colors, and social links in `_config.yml`
- RSS feed and free hosting on GitHub Pages

## Use it yourself

You need Ruby 3.2 or 3.3 and Bundler.

```bash
git clone https://github.com/brcodes/brcodes.github.io.git
cd brcodes.github.io
bundle install
bundle exec rake serve   # live reload at http://127.0.0.1:4000
bundle exec rake test    # build, regression tests, link check
```

**Make it yours:** edit `_config.yml` and `_includes/about.html`, then replace `img/profile.jpg`, `img/og-image.jpg`, the favicons, and the CV in `files/`.

**Add a card:** put images in `img/` and create `_posts/2026-01-01-my-project.markdown`:

```yaml
---
layout: default
grid-position: 7              # order in the grid; must be unique
card-title: 'My<br>Project'
modal-title: My Project in Detail
thumbnail-img: /img/thumb.png
thumb-fill: '#e6f3ff'         # card background
carousel-mode: slideshow      # or click-through
modal-images:                 # for a single image, use modal-img
  - /img/one.png
  - /img/two.png
alt: Short description of the images
date-range: 2026
role: Developer
field: Web Development
description: |
  Markdown works here, including **bold**, lists, and [links](https://example.com).
---
```

**Deploy:** set `url` in `_config.yml` (and `baseurl` for a project site), choose **Settings → Pages → Source: GitHub Actions**, and push to `main` or `master`.

## Credits

Built on [Freelancer Jekyll](https://github.com/jeromelachaud/freelancer-theme) by Jerome Lachaud and [Freelancer](https://startbootstrap.com/theme/freelancer) by Start Bootstrap. Released under the [MIT license](LICENCE).
