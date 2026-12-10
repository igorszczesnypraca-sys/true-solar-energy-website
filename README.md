# 🌞 True Solar Energy: company website

**Live site:** [truesolarenergy.pl](https://truesolarenergy.pl)

The website of **True Solar Energy**, a photovoltaics and energy storage company from Jedlnia-Letnisko. A real client project: I built the site from scratch, without a CMS or framework, and have looked after it since October 2026.

![Home page](docs/home.jpg)

## What I did

- **Designed and built the website** from scratch in plain HTML, CSS and JavaScript
- **Bought and set up the domain** truesolarenergy.pl
- **Set up the company e-mail** and connected the mailbox to Outlook
- **Ongoing maintenance**: content updates and changes requested by the client, e.g. reworking the offer to focus on photovoltaics and energy storage

## Features

- 🌍 **3 languages: Polish, English, Ukrainian.** My own translation system (`data-i18n` attributes + a dictionary in JS); the chosen language is saved in `localStorage`.
- 🌙 **Light / dark mode** with a toggle; the choice is remembered between visits.
- 📱 **Fully responsive** layout with a hamburger menu on phones.
- ✉️ **Working contact form**: sent in the background (AJAX, `fetch`) through FormSubmit, without reloading the page.
- ✨ **Scroll animations** with `IntersectionObserver` and a "back to top" button.
- 🗺️ Embedded Google Map with the company's location.
- Pages: home, offer (photovoltaics, energy storage), gallery, contact.

| Sections on the home page | Phone view |
|---|---|
| ![Sections](docs/sekcje.jpg) | ![Phone view](docs/mobile.jpg) |

## Tech stack

`HTML5` · `CSS3` (custom properties, Flexbox, Grid, media queries) · `JavaScript (vanilla)` · `Web Storage API` · `FormSubmit`

## Project structure

```
├── index.html        # home page
├── oferta.html       # offer overview
├── oferta-pv.html    # photovoltaics
├── oferta-mag.html   # energy storage
├── galeria.html      # gallery
├── kontakt.html      # contact form + map
├── style.css         # all styles, light and dark theme
├── script.js         # translations, theme, menu, animations
└── *.jpg / *.png     # images and logo
```

## How to run locally

No build step needed: open `index.html` in a browser.
