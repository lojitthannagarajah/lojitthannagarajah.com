# lojitthannagarajah.com

The portfolio site for **LN Web Studio**, my web design side business in Melbourne.

**Live:** [lojitthannagarajah.com](https://lojitthannagarajah.com)

![The interactive desk in dark mode](docs/desk-dark.jpg)

## What it is

A one-page site built around an interactive, cartoon-style illustration of my desk. Instead of a list of services, visitors explore the desk:

- **Clickable labels** on the desk open short cards: what I build, how I build it, how working together goes, where I'm based, and how to get in touch.
- **Easter eggs:** pet the cat (it wakes up and meows), give the guy a sip of coffee, or switch on the lamp to focus the room. A sticky-note to-do list ticks itself off as you find them.
- **The desk builds itself** as it scrolls into view: the outline draws on, the monitors switch on, the kit drops onto the desk and he rolls in on his chair.
- **Live details:** the desk clock shows the current Melbourne time and temperature.

## Three themes

A rotary dial in the header switches between **Light** (bone), **Midnight** (navy, with twinkling stars and the odd shooting star) and **Dark**. The choice is remembered on each device.

| Light | Midnight | Dark |
|---|---|---|
| ![Light](docs/desk-light.jpg) | ![Midnight](docs/desk-midnight.jpg) | ![Dark](docs/desk-dark.jpg) |

![The landing page in Midnight mode](docs/hero-midnight.jpg)

## Built for phones too

On phones the desk gives a guided tour. The cards appear as story cards above the desk with progress bars, step through on their own, and hand over the moment you tap.

![Phone story cards](docs/phone-story-cards.jpg)

## How it's built

- **Plain HTML, CSS and JavaScript** in a single page. No framework and no build step.
- **Hand-drawn SVG** for the desk, the person, the cat and every item on the desk, with outlines that follow the theme.
- **[GSAP](https://gsap.com) + ScrollTrigger** for the scroll-in build and his body language: wind-up before pushing off, leaning into the turn, settling when the chair stops.
- **CSS animations** for everything else, and all motion is turned off for visitors who prefer reduced motion.
- **Fonts:** Bungee Shade, JetBrains Mono, Space Grotesk, Silkscreen, Caveat and Special Elite, self-hosted as `woff2`.
- **APIs:** [Open-Meteo](https://open-meteo.com) for the temperature. No keys and no tracking cookies.
- **Hosting:** Cloudflare (static assets on Workers), with redirects from the old WordPress addresses in `_redirects`.

## Files

```
index.html            the whole site
assets/fonts/         self-hosted web fonts
assets/work/          project screenshots
assets/               logo and profile photo
_redirects            old WordPress links → new sections
og-image.png          share preview
favicon.ico, icon-*   browser and home-screen icons
robots.txt, sitemap.xml
docs/                 screenshots for this README
```

## Run it locally

Any static server works, for example:

```
python3 -m http.server
```

Then open http://localhost:8000.

---

© Lojitthan Nagarajah. All rights reserved. The code is here to show how the site was built. Please don't reuse the design or artwork.
