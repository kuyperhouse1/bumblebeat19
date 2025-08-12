
# Bumblebeat Sentinel (Non‑Acoustic)

A lightweight React + Vite web app that computes a 0–100 **heart‑wellness trend score**
from common metrics (VO₂ Max, Resting HR, HRV, Systolic/Diastolic BP, Activity Minutes)
and displays a 12‑cell honeycomb.

> **Disclaimer:** Not a medical device. For general wellness only.

## 🚀 Run locally
```bash
npm install
npm run dev
```
Open the URL shown by Vite (default: http://localhost:5173).

## 🧮 Scoring
- Higher is better: VO₂ Max, HRV, Activity Minutes
- Lower is better: Resting HR, Systolic BP, Diastolic BP
- Each metric contributes via normalized change vs baseline, clamped to [-1, +1].
- Weighted sum is centered at **50** and clamped to **0–100**.

## 📦 Build
```bash
npm run build
npm run preview
```

## 🌐 Deploy to GitHub Pages
1. Create a new GitHub repo and push this project.
2. In `vite.config.ts`, `base: './'` is already set for static hosting.
3. Build and push the `dist/` folder to a `gh-pages` branch:
   ```bash
   npm run build
   git subtree push --prefix dist origin gh-pages
   ```
   Or use a GitHub Actions Pages workflow.

## 🔐 Notes
- All computation is client‑side.
- Data persists in `localStorage` under `bb-sentinel-state`.
- Inputs accept blanks; weights re‑normalize when metrics are missing.
