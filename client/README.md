# Doppelgang-Car client

Nuxt 3 frontend for [Doppelgang-Car](../README.md). Upload a photo on the home page and the app posts it to the Flask API.

The interface title is **Doppelgan-Car**. Routes:

- `/` — upload and result
- `/about` — short description (the default layout does not mount the navbar, so open this path directly)

## Setup

```bash
npm install
cp .env.example .env
npm run dev
```

The dev server is at <http://localhost:3000>. Start the API in `../server` as well, or set `VITE_API_URL` to an API you can reach. Restart `npm run dev` after changing `.env`.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run generate` | Static generation |
| `npm run preview` | Serve the production build locally |

Nuxt reads `nuxt.config.ts`. A `nuxt.config.js` with the same settings is also in this folder.

The public site is <https://doppelgang-car.vercel.app>.
