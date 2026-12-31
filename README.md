# Internship Group A — Smart WiFi LED Lighting

A single-page showcase for our **Diploma in Electrical Engineering** internship (Group A).
We built a smart addressable RGB LED lighting system: an **ESP32** running **WLED** drives
10 metres of **WS2811B** LED strips, controlled over WiFi from the WLED phone app.

The site was rebuilt in a new **"Copper & Paper" lab-notebook theme** — warm paper tones,
editorial serif headlines, blueprint-blue schematics, a live LED ticker and a taped-field-photo
look — with an optional **night-shift** dark variant.

## Run it

No build step. Either open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8080
# then open http://localhost:8080
```

Everything (fonts, photos) is self-hosted, so the site works offline.

## Project structure

```
INTERSHIP-GROUP-A/
├─ index.html            # the whole site (HTML + CSS + JS, self-contained)
├─ fonts/                # self-hosted Fraunces, Manrope, IBM Plex Mono (woff2)
├─ images/
│  ├─ project-1.jpeg …   # full-size photos (1800px, used by the lightbox)
│  └─ thumbs/
│     └─ project-1.jpeg …# smaller card versions (900px, used by the gallery)
├─ README.md
```

## How to customize

**Photos, captions and alt text** live in one place — the `PROJECTS` array inside
`<script>` near the bottom of `index.html`:

```js
const PROJECTS = [
  { src: "images/project-1.jpeg", thumb: "images/thumbs/project-1.jpeg",
    w: 1620, h: 1800, tw: 810, th: 900,
    name: "The team & the test bench",
    desc: "Short caption shown under the photo and in the viewer.",
    alt: "Description for screen readers and search engines." },
  ...
];
```

- **Rename a photo** → edit `name` / `desc` / `alt`.
- **Add or remove a photo** → add or delete an entry (numbers, counter and viewer update automatically).
  Drop the full image in `images/` and a smaller copy in `images/thumbs/`, then set `src`, `thumb`,
  `w`/`h` (full size) and `tw`/`th` (thumbnail size).
- **Change the text** → edit the hero, "The build" steps/specs, roster and footer directly in `index.html`.
- **Theme colours** → all colours are CSS variables at the top of `<style>`:
  `:root` is the paper theme, `html[data-theme="night"]` is the night-shift variant.
- **Project specs shown on the page** (LED setup, wiring, WiFi credentials) are in the three
  `.spec` cards under `#build`.

## Features

- New theme with a **paper ↔ night-shift toggle** (saved in `localStorage`).
- Sticky header with scroll-spy navigation and an LED ticker.
- Animated blueprint schematic (phone → WiFi → ESP32 → LED strip) and taped snapshot.
- Signal-flow explainer plus three spec sheets (lighting, power & wiring, network).
- Editorial masonry gallery with numbered captions, staggered reveals and lazy-loaded responsive images.
- Accessible fullscreen lightbox: keyboard `←` / `→` navigate, `Esc` closes, swipe on touch,
  focus trap and focus restore, ARIA live updates.
- Fully responsive (mobile → desktop), respects `prefers-reduced-motion`, visible focus rings,
  skip link, and a graceful "Image unavailable" fallback with one automatic retry.
