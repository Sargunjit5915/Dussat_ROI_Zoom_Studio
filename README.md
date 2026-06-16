# ROI Zoom Studio — Web Edition
### Dussat Global Technologies

A browser-based tool to load any video and zoom into a Region of Interest
interactively. Runs on **Mac, Windows, Linux, and tablets** — no install.
All processing happens in the browser; **the video never leaves the device.**

---

## Deploy to Vercel

**Option A — drag & drop (no tools needed)**
1. Go to https://vercel.com and sign in (free).
2. Click **Add New… → Project → Deploy** and drag this whole folder in,
   OR go to https://vercel.com/new and drop the folder onto the page.
3. Vercel gives you a live URL in a few seconds. Share it with anyone.

**Option B — Vercel CLI**
```bash
npm i -g vercel
cd dussat_roi_web
vercel            # follow the prompts; accept defaults
vercel --prod     # promote to your production URL
```

**Option C — GitHub**
1. Push this folder to a GitHub repo.
2. In Vercel: **Add New → Project → Import** that repo. Deploy.
   (No build step — it's a static site. Framework preset: "Other".)

> It's a single static `index.html`, so any static host works too
> (Netlify, GitHub Pages, Cloudflare Pages, or just open the file locally).

---

## Using the app
- **Open video** or drag a file onto the page
- **Drag a box** on the video → zoom into that region (repeat to zoom further)
- **Mouse wheel** → zoom in/out at the cursor
- **Zoom +/−**, **Reset**, **Fullscreen** buttons
- **Arrow keys** → pan while zoomed · **Space** → play/pause · **R** reset · **F** fullscreen
- **Snapshot** → download current view as PNG
- **Export** → records the zoomed playback to a `.webm` (real-time, no audio)

## Notes
- Export records in real time (it plays the clip through once while capturing)
  and produces a `.webm`; it does not include audio.
- Plays formats the browser supports (MP4/H.264, WebM). Some `.avi`/`.mkv`
  may not play in-browser — the desktop app handles those.

(c) 2026 Dussat Global Technologies. All rights reserved.
