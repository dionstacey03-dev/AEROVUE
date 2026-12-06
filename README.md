# AEROVUE

**Innovation meets intelligent design.**

AEROVUE is a web application built with React, TypeScript, and Vite. This repository contains the frontend application and its development configuration.

> **Project status:** Initial source upload. The supplied archive included frontend application code; the backend directories contained only local virtual-environment scaffolding, so no backend source has been included.

## Tech stack

- React 19
- TypeScript
- Vite
- Tailwind CSS 4
- Lucide React
- Recharts

## Project structure

```text
AEROVUE/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── App.tsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.tsx
│   ├── package.json
│   └── vite.config.ts
├── .gitignore
└── README.md
```

## Getting started

Requirements: Node.js 20.19+ or 22.12+ and npm.

```bash
cd frontend
npm install
npm run dev
```

## Available scripts

```bash
npm run dev      # Start the Vite development server
npm run build    # Type-check and create a production build
npm run lint     # Run ESLint
npm run preview  # Preview the production build locally
```

## Production build

```bash
cd frontend
npm ci
npm run build
```

The generated production files are written to `frontend/dist/`.

## Deployment

The frontend can be deployed to a static hosting provider such as Vercel. Set the project root directory to `frontend`, the build command to `npm run build`, and the output directory to `dist`.

## Repository hygiene

Local virtual environments, installed dependency directories, build outputs, local environment files, and editor files are intentionally excluded. Install dependencies from the lockfile with `npm ci` rather than committing `node_modules`.

## License

No license has been added yet. All rights remain with the project author unless a license is added to this repository.
