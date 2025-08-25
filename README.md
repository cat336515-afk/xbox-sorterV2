# Xbox Sorter

A small Next.js app to sort and filter a list of Xbox games. Built with the App Router and Tailwind CSS.

## Features
- Sort by Title, Genre, Release Year, or Metascore
- Asc/Desc toggle
- Search box and quick filters
- Data lives in `data/games.json` (replace with your own)

## Local dev
```bash
npm ci
npm run dev
```
Visit http://localhost:3000

## Build
```bash
npm run build
npm start
```

## Deploying with Vercel + GitLab
1. Push this repo to a new GitLab project.
2. In Vercel, **New Project → Import Git Repository → GitLab → Authorize → Select your repo**.
3. Framework: **Next.js** (auto-detected), Build: `npm run build`, Output: `.next` (auto).
4. Click **Deploy**. Every push to your default branch will redeploy.
