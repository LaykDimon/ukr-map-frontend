# Ukrainian Demographic Map: frontend

An interactive map of notable people and where they were born, built from Wikipedia and Wikidata.
I made it for my master's thesis on cultural heritage data.

**[Open the map](https://ukr-map-frontend.onrender.com/)** (free hosting, so the first load can take a minute or two)

![Map with clustered birthplaces](docs/map.png)

## What it does

- Shows birthplaces on a map and groups nearby ones into clusters
- Filters by category, birthplace, birth year and date
- Finds people by name, or inside a radius or polygon drawn on the map
- Has a timeline and a statistics page with charts
- Lets signed-in users suggest corrections, which an admin reviews
- Exports the filtered list as JSON
- Has light and dark themes

## Built with

React, TypeScript, Redux Toolkit, Leaflet, Supercluster and Recharts. Tested with Jest and Cypress.

## Run it locally

You need Node.js 20, pnpm and the [backend](https://github.com/LaykDimon/ukr-map-backend) running on port 8000.

```bash
pnpm install
pnpm start
```

The app opens at http://localhost:3000. To use another backend address, set `REACT_APP_API_URL` in a `.env` file.

| Command | What it does |
|---|---|
| `pnpm test` | Unit tests |
| `pnpm cy:run` | Browser tests (the app must be running) |
| `pnpm storybook` | Component previews |
| `pnpm build` | Production build |

## Data

Biographical data comes from Ukrainian Wikipedia and Wikidata. Map data © OpenStreetMap contributors, tiles © CARTO.
