# Cervinia–Valtournenche–Zermatt Snowboard Route & GPS App

An offline-ready Progressive Web App (PWA) for snowboard routes, connected lift & piste junctions, lift hours, international border cutoff countdowns, and a live GPS route checker across **Breuil-Cervinia**, **Valtournenche**, and **Zermatt** (Dec 15–18, 2026).

**Live HTTPS App:** https://rschutzman95.github.io/cervinia-zermatt-gps/

## Features

- **100% Offline-Ready:** Zero external CDN dependencies—all CSS, SVG maps, coordinates, lift hours, and routes are precached by `sw.js` using a stale-while-revalidate strategy so the app opens instantly even on weak or zero mountain signal.
- **Live On-Mountain GPS (No Cell Data Required):** Phone GPS hardware works offline over HTTPS; plots your live position onto the connected trail schematic, checks whether you are on/near/off the active route, and triggers location-aware Swiss border (`14:50`) & Valtournenche (`15:50`) cutoff alerts.
- **Real-Time Mountain Clock (CET):** Auto-selects today's riding day (`Europe/Rome` time), highlights the active time block, and counts down to the next lift or border cutoff.
- **Interactive Connected Map & Simulator:** Tap any station, lift, piste, valley, or flat-trap warning to inspect details, or preview any day's route with **Simulate Route** and **Test GPS Location**.
- **Daylight / Dark Theme:** Follows your phone's system appearance automatically, with a quick header toggle for bright-snow legibility.

## Install on Your Phone Before Heading Up (Offline Mountain Use)

Open the live link once while on hotel Wi-Fi so the Service Worker caches all assets (**Offline Ready** badge appears in the header):

- **iPhone (Safari):** Tap **Share** → **Add to Home Screen** → **Add**.
- **Android (Chrome):** Tap the **⋮** menu → **Add to Home screen** / **Install app**.

## Rebuilding CSS Locally

If you edit utility classes in `index.html` or custom styles in `src/input.css`, regenerate `styles.css`:

```bash
npm install
npm run build:css
```
