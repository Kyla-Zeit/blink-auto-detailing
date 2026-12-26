# Blink Auto Detailing

**[View the live site](https://kyla-zeit.github.io/blink-auto-detailing/)**

A responsive Angular 17 website for Blink Auto Detailing, a premium auto detailing business in Grimsby, Ontario, serving the Niagara region.

## What's on the site

- Hero, services, and about sections covering premium detailing, graphene coating, ceramic coating, and luxury-vehicle care
- Gallery and customer reviews sections
- Contact cards with phone, email, address, and hours, plus a tap-to-call booking button
- Smooth-scrolling single-page navigation, responsive from phone to desktop

## Tech stack

Angular 17, TypeScript, component-scoped CSS, GitHub Actions, and GitHub Pages.

## Run locally

```bash
git clone https://github.com/Kyla-Zeit/blink-auto-detailing.git
cd blink-auto-detailing
npm install
npm start
```

Then open the local URL Angular prints, normally `http://localhost:4200`.

## Build and deployment

```bash
npm run build
```

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds with the `/blink-auto-detailing/` base path and deploys to GitHub Pages.

## Scope

A front-end marketing site. Bookings and quotes happen by phone or email; there is no online booking system, payment processing, or form backend in this repository.

## Licence

No licence file is included, so no licence to reuse this code is granted.
