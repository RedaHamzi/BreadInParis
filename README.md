# Bread In Paris

A responsive one-page landing page for a French bakery/bistro concept, built with HTML, custom CSS, Bootstrap 5, and Vue 2.

## Overview

Bread In Paris is a static front-end template for "La Lune French Bistro". It presents a Paris-inspired story, menu highlights, customer testimonials, and contact details in a single scrollable page. The content is demo copy with placeholder contact information.

The design was built during a front-end learning project; the brand, story, reviews, and contact details are placeholders to replace.

## Features

- **Hero section:** "A Taste of Paris" headline, "Dine with Us" prompt, and food imagery.
- **Story section:** chef/founder story with a sidebar and photo layout.
- **Menu highlights:** "Flavors of France" with appetizers, mains, and sweet endings.
- **Testimonials:** "Love for La Lune" section with three customer quotes.
- **Contact/visit section:** phone, email, and address placeholders.
- **Mobile navigation overlay:** Vue 2 controls the menu overlay, toggle icon, and open/closed state.
- **Responsive layout and styling:** Bootstrap grid, custom CSS/SCSS, and locally bundled images and icons.

The "book now" prompt and contact details are presentation-only in this repo; there is no booking backend.

## Tech stack

- HTML5, CSS3/SCSS
- Bootstrap 5.0.2 (vendored locally)
- Vue.js 2.7.14 (vendored locally) for the navigation toggle
- Font Awesome (local CSS, JavaScript, and webfonts)
- Dosis font imported from Google Fonts in `css/style.css`

## Project structure

```text
BreadInParis/
|-- index.html              Single-page layout
|-- css/                    Bootstrap, Font Awesome, custom framework, style.css, SCSS sources/maps
|-- js/                     Bootstrap bundle, Font Awesome JS, Vue 2
|-- imgs/                   Bakery, food, and visit photos
|-- webfonts/               Font files
`-- README.md
```

## Getting started

No installation or build step is required.

1. Open `index.html` in a modern browser.
2. Resize the window to test the mobile and desktop layouts.
3. Click the menu toggle to open or close the navigation overlay.

An internet connection is needed to load the Dosis font from Google Fonts. Everything else is bundled locally.

## Customization

- Replace the placeholder text, phone number, email, address, and images in `index.html` and `imgs/`.
- Edit `css/style.css` or the SCSS sources (`css/style.scss`, `css/myFreamwork.scss`). The SCSS files are provided as source; there is no configured Sass build script, so either compile them with your preferred Sass tool or edit the compiled CSS directly.
- The navigation behavior is a small Vue instance at the bottom of `index.html`.

## License

No license file is included. This repository is a front-end practice/template project with demo branding, copy, and third-party assets. Any material derived from a tutorial or third-party template, as well as bundled libraries, fonts, icons, and images, remains subject to its original terms.
