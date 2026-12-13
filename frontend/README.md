# AEROVUE — Frontend

This directory contains the AEROVUE web application, built with React 19, TypeScript, Vite 8 and Tailwind CSS 4. The repository root README describes the product scope and deployment layout.

## Requirements

- Node.js 22 (or a compatible supported Node.js release).
- npm.

## Install and run

From this directory:

```bash
npm ci
npm run dev
```

Vite starts the local development server and prints its URL in the terminal.

## Quality checks

Run ESLint:

```bash
npm run lint
```

Create a type-checked production build:

```bash
npm run build
```

Preview the production output:

```bash
npm run preview
```

The build output is written to `dist/`. The root GitHub Actions workflow runs dependency installation, linting and the production build on pushes and pull requests targeting `main`.

## Deployment

Configure the hosting provider's project root as `frontend`, build command as `npm run build`, and output directory as `dist`. Install from the committed `package-lock.json` with `npm ci`.

## Repository hygiene

Do not commit `node_modules/`, `dist/`, local environment files, credentials or private keys. Keep any future client-visible configuration limited to non-secret public values; secrets must remain in server-side environment variables.

## License

No license has been declared. All rights remain with the project author unless a license is added.
