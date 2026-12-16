# Гласот на езерото — GPS аудио водич за Охридско Езеро

**Гласот на езерото** (The Voice of the Lake) turns a phone or tablet on a tour boat into an automatic, multilingual tour guide for Lake Ohrid. When the boat sails into a stop's zone, the story of that place is read aloud in the chosen languages, one after another.

Live site: https://lakevoice.netlify.app

## How it runs

This is a TanStack Start (React 19) application that needs a server: logins, boat accounts, the admin pages, speech audio and the radio proxy all run on **Netlify** (server functions, Netlify Database, Netlify Blobs and an edge function). It cannot run on GitHub Pages or as plain static files.

Netlify builds it automatically from the `main` branch:

- build command: `vite build`
- publish directory: `dist/client`
- environment variables: `ADMIN_PASSWORD`, `VITE_GOOGLE_MAPS_API_KEY`

Do not upload built files (`*.js`, `*.css`, `index.html`) to the repository root. Only the source below belongs in Git.

## Repository layout

```
src/                       application source (routes, components, tour content, server code)
db/                        database schema (Drizzle)
netlify/database/migrations/  database migrations (never edit or delete applied ones)
netlify/edge-functions/    radio stream proxy
public/                    icons, manifest and photos
netlify.toml, package.json, pnpm-lock.yaml, vite.config.ts, tsconfig.json   configuration
```

Tour content (stops, zones, stories in every language) is in `src/data/tour.ts`. See `AGENTS.md` for the full architecture.

## Run locally

```bash
pnpm install
netlify dev
```
