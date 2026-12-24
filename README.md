# Personal Portfolio

The source code of my portfolio website, which presents my projects, services and contact details in three languages.

**Status:** builds successfully; not currently deployed

![Projects page of the portfolio](docs/screenshots/projects.jpg)

## Features

- Home, projects, services, technologies, about and contact pages
- Uzbek, Russian and English content
- Project list with category filters
- Contact form that sends messages through Formspree
- Animations that respect the visitor's reduced-motion setting
- Optional Google Analytics, loaded only when an ID is configured

## Tech stack

React 19, TypeScript, Tailwind CSS 3, Framer Motion and Vite 7.

## Architecture

```text
src/
  pages/        one component per page
  components/   navigation, hero, cards and footer
  content/      profile details and page content
  i18n.ts       translations and project entries
  lib/motion.ts shared animation settings
```

Pages are selected from the URL hash (for example `#projects`), so the site works on any static host without rewrite rules.

## Getting started

You need Node.js 20.19 or newer and npm.

```bash
git clone https://github.com/LatipovYusuf444/Projects-Portfolio.git
cd Projects-Portfolio
npm ci
npm run dev
```

### Environment variables

Copy `.env.example` to `.env.local` and fill in your own values.

| Variable | Required | Description |
| :-- | :-- | :-- |
| `VITE_FORMSPREE_ENDPOINT` | For the contact form | Formspree form URL |
| `VITE_GA_ID` | No | Google Analytics measurement ID |

## Scripts

| Command | Description |
| :-- | :-- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

There are no automated tests.

## My contribution

I made every commit in this repository.
