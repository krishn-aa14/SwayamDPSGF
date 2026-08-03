# Skill India Hub

A platform connecting learners across India with vocational courses, internships,
mentors and real jobs — from part-time work near home to full-time salaried roles.

## Getting started

```bash
npm install
npm run dev
```

The dev server prints a local URL when it boots.

## Scripts

| Script | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | ESLint + Prettier check |
| `npm run format` | Format the codebase |

## Stack

- **TanStack Start** — file-based routing and SSR (`src/routes/`)
- **React 19** + **TypeScript**
- **Tailwind CSS v4** — design tokens live in `src/styles.css`
- **Framer Motion** — scroll reveals and transitions
- **Lucide** — icon set

## Project structure

```
src/
  routes/       File-based routes. routeTree.gen.ts is generated — do not edit.
  pages/        Page components rendered by thin route files.
  components/   Shared UI (Navbar, Footer, Cards, Illustrations, Reveal…).
  data/         Mock data layer — swap for real API calls when wiring a backend.
  context/      Auth context provider.
  lib/          Router compatibility shim, error reporting, scroll helpers.
  styles.css    Design tokens and component classes.
```

## Design system

Tokens are defined in `src/styles.css` under `@theme`:

- **Surfaces** — `.card`, `.panel`, `.glass` (rounded, soft layered shadows)
- **Controls** — `.btn-primary`, `.btn-ghost`, `.btn-dark`, `.input`, `.filter-pill`, `.chip`
- **Hover-reveal cards** — `.reveal-wrap` / `.reveal-body`. Collapsed by default,
  expanded on `:hover` **and** `:focus-within` so keyboard users get the same
  detail. Height is animated via `grid-template-rows` so it adapts to content.
- **Type scale** — `.type-hero`, `.type-xl`, `.type-lg`, `.type-md`, `.type-lede`

Illustrations in `src/components/Illustrations.tsx` are hand-written inline SVG —
no 3D libraries, no external image dependencies.

## Data

`src/data/mock.ts` holds organizations, courses, jobs and internships.
`src/data/topics.ts` holds the skills library, roadmaps, schemes and events.
Both are plain exports, so replacing them with API or database calls does not
require touching component code.
