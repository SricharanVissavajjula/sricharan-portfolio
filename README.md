# Sricharan Vissavajjula — Interactive Portfolio

A zero-scroll, spatial interactive portfolio built with pure HTML, CSS, and JavaScript (no build step, no external CDN dependencies).

## What's Inside

- **01 · Arena** — Live HTML5 tennis-court physics canvas where your cursor/finger volleys a ball, plus a 3D tilt Developer Credential Pass and discipline switcher (`Android` / `Angular` / `React`).
- **02 · Racketmates** — Interactive 3D Android device preview showcasing the live company app ([racketmatesapp.com](https://racketmatesapp.com/)) with switchable sports (Tennis, Pickleball, Padel, Badminton), user personas, Events RSVP, and Chat views.
- **03 · Career Deck** — Clickable 3D stacked experience cards spanning `2023 → Present`, paired with a live dossier panel, education (`GITAM University, Bengaluru`), and certifications.
- **04 · Projects Lab** — Interactive vanilla HTML/CSS/JS browser recreations of original Angular and React projects:
  - Bus Booking Seat Picker (recreation of `Angular v17–19` / TypeScript project)
  - Fresh Market Reactive Cart (recreation of `NgRx` / `RxJS` project with mock action log)
  - Inventory Management Grid (recreation of `React.js` / REST API UI)
- **05 · Skill Constellation** — Draggable spring-physics sandbox with category filters and a live Skill Inspector.
- **06 · Contact** — Working interactive CLI terminal (`help`, `whoami`, `github`, `resume`, `racketmates`, `exp`, `skills`, `certs`, `hire`, `theme`, `rally`, `clear`) plus a 3D flip card with quick-copy channels, GitHub profile link, downloadable `Sricharan_Vissavajjula_Resume.pdf`, and a mailto note composer.
- **Extras** — Command Palette (`Ctrl+K` / `⌘K`), synthesized Web Audio sound effects toggle, Night Court / Day Court themes, and a leveled-up **Rally** mini-game (AI Match / Solo Wall, spin physics, speed tiers).

## Run Locally

Open `index.html` directly in any modern browser, or serve it with:

```bash
python3 -m http.server 8000
```

## Deploy

Because the entire site is a single self-contained `index.html`, you can deploy it in seconds on:
- **GitHub Pages** — push `index.html` to a repo and enable Pages from the `main` branch.
- **Vercel / Netlify** — drag and drop the `sricharan-portfolio` folder (zero build command required).
