# 🌞 True Solar Energy: company website

**Live site:** [truesolarenergy.pl](https://truesolarenergy.pl)

🇬🇧 English · [🇵🇱 Wersja polska poniżej](#-wersja-polska)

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

---

## 🇵🇱 Wersja polska

**Strona na żywo:** [truesolarenergy.pl](https://truesolarenergy.pl)

Strona internetowa firmy **True Solar Energy** z Jedlni-Letniska, która zajmuje się fotowoltaiką i magazynami energii. To prawdziwe zlecenie dla klienta: zbudowałem stronę od zera, bez CMS-a i frameworków, i zajmuję się nią od października 2026.

### Co zrobiłem

- **Zaprojektowałem i zbudowałem stronę** od zera w czystym HTML, CSS i JavaScript
- **Kupiłem i skonfigurowałem domenę** truesolarenergy.pl
- **Skonfigurowałem pocztę firmową** i podłączyłem skrzynkę do Outlooka
- **Na bieżąco utrzymuję stronę**: aktualizuję treści i wprowadzam zmiany zlecone przez klienta, np. przebudowę oferty tak, by skupiała się na fotowoltaice i magazynach energii

### Funkcje

- 🌍 **3 wersje językowe: polska, angielska, ukraińska.** Własny system tłumaczeń (atrybuty `data-i18n` + słownik w JS); wybrany język zapisuje się w `localStorage`.
- 🌙 **Tryb jasny i ciemny** z przełącznikiem; wybór jest zapamiętywany między wizytami.
- 📱 **Pełna responsywność** i menu „hamburger” na telefonach.
- ✉️ **Działający formularz kontaktowy**: wysyłka w tle (AJAX, `fetch`) przez FormSubmit, bez przeładowania strony.
- ✨ **Animacje przy przewijaniu** (`IntersectionObserver`) i przycisk „do góry”.
- 🗺️ Osadzona mapa Google z lokalizacją firmy.
- Podstrony: strona główna, oferta (fotowoltaika, magazyny energii), galeria, kontakt.

### Technologie

`HTML5` · `CSS3` (zmienne CSS, Flexbox, Grid, media queries) · `JavaScript (vanilla)` · `Web Storage API` · `FormSubmit`

### Jak uruchomić

Nie trzeba niczego instalować: wystarczy otworzyć `index.html` w przeglądarce.
