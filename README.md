# PPRI Dashboard 2026 — DMIMS

**2026 Pre-Placement Readiness Index** — MBA FY Analytics Dashboard

## Stack
- React 18 + Vite 5
- Recharts 2
- Google Fonts (Syne + DM Sans)

## Local Development

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Deploy to Vercel

### Option A — Vercel CLI
```bash
npm install -g vercel
npm run build   # verify build passes
vercel          # follow prompts
```

### Option B — GitHub + Vercel UI
1. Push this folder to a GitHub repo
2. Go to vercel.com → New Project → Import your repo
3. Framework: **Vite** (auto-detected)
4. Build Command: `npm run build`
5. Output Directory: `dist`
6. Click Deploy ✅

## Project Structure
```
ppri-dashboard/
├── public/
│   └── favicon.svg
├── src/
│   ├── main.jsx          ← React entry point
│   ├── App.jsx           ← Root component
│   └── PPRIDashboard.jsx ← Full dashboard (data embedded)
├── index.html            ← Google Fonts loaded here
├── vite.config.js
├── vercel.json           ← SPA routing fix
└── package.json
```
