# Qin Bei — Engineering Portfolio

A personal portfolio built with [Astro](https://astro.build/).

## Getting started

Requirements: Node.js `>=22.12.0`.

Install dependencies and start the local development server:

```sh
npm install
npm run dev
```

The site is served at `http://localhost:4321/portfolio/`. To start Astro's background dev server instead, run:

```sh
npx astro dev --background
```

Manage that server with `npx astro dev status`, `npx astro dev logs`, and `npx astro dev stop`.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server in the foreground |
| `npm run build` | Build the production site into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run astro -- --help` | Show Astro CLI help |

## Project structure

```text
src/pages/       Homepage and project detail pages
public/images/   Portfolio photography and project images
public/          Static assets, including the favicon
```

Astro generates routes from files in `src/pages/`. Project images are served from `public/images/`.

## Deployment

The Astro site configuration sets the canonical site URL to `https://qin-bei.github.io` and the deployment base path to `/portfolio`.

For Astro documentation, see [docs.astro.build](https://docs.astro.build/).
