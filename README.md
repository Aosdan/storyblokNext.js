# Storyblok + Next.js

A headless-CMS website built with **Next.js 15 (App Router), TypeScript,
React 19 and Tailwind CSS 4**, with content managed in
[Storyblok](https://www.storyblok.com/) via `@storyblok/react`.

## Stack

- **Next.js 15** with the App Router and Turbopack dev server
- **TypeScript** throughout
- **Storyblok** as headless CMS (`@storyblok/react`) — content is modelled
  as reusable bloks and rendered by matching React components
- **Tailwind CSS 4** with shadcn-style component setup (`components.json`,
  class-variance-authority, tailwind-merge)
- **Leaflet / react-leaflet** for maps, **Motion** for animation,
  **Lucide** icons

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
```

You need a Storyblok space and its preview access token configured in the
project's environment (`.env.local`) for live content; without it the app
shell still builds.

```bash
npm run build    # production build
npm run lint     # ESLint
```

## Structure

- `app/` — routes and layouts (App Router)
- `components/` — UI and Storyblok blok components
- `lib/` — Storyblok client setup and shared helpers
