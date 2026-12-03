# Primordia — Phone branch (v7.0-phone)

The phone build of Primordia, tuned for an iPhone XR (A12) and set up to install as a home-screen app.

## Branches
| Branch | File | Target |
|---|---|---|
| **Phone** (this folder) | `index.html` | iPhone first; still runs on PC |
| PC / main | `pc-primordia-v7.html` | Desktop performance is the benchmark |

Both branches use the **same genome format**: a creature saved on one runs on the other.
The phone caps the cortex at 48 neurons and runs it at 10 Hz; the genes are unchanged, so a PC lineage
with a 96-neuron cortex simply runs as a 48-neuron version here.

## What differs from the PC branch
- Cortex: 10 Hz (PC: 20 Hz), at most 48 neurons (PC: 128). About 25% faster simulation.
- Sensing fast path (same results as before, just cheaper).
- Render governor: lowers resolution, then frame rate, if the phone can't hold 45 fps. It never changes the simulation itself.
- Battery saver (World panel): 30 fps, lower resolution.
- Autosave & resume: saves on the device every 2 minutes and whenever the app goes to the background.
- Benchmark (World panel): measures this device; "Copy result" puts the numbers on the clipboard.
- Offline: after the first visit it runs without a connection.

## Live app
https://barkerd7.github.io/primordia/ (served by GitHub Pages from `main`)

## Install it on the iPhone (about 5 minutes, one time)
Home-screen apps need the files on their own https website. Two free ways:

**Netlify Drop (easiest, from a computer):**
1. Go to https://app.netlify.com/drop and drag this whole `primordia-phone` folder onto the page.
2. Open the https address it gives you in **Safari** on the iPhone.
3. Tap Share → **Add to Home Screen** → Add.

**GitHub Pages:** put these files in a repository, then Settings → Pages → deploy from the main branch.
Open the `https://<you>.github.io/<repo>/` address in Safari and Add to Home Screen.

Opened from the home screen it runs full-screen, without Safari's bars, and offline.

## Updating
Replace `index.html`, then bump `CACHE` in `sw.js` (for example `primordia-phone-7.0.1`) and redeploy.
The phone picks up the new build the next time the app is opened while online.

## Toward an App Store app (later)
The same folder can be wrapped with Capacitor (`npx cap add ios`) into a native iOS project.
That step needs a Mac with Xcode and an Apple Developer account ($99/year).
