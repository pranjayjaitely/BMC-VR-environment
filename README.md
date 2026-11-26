# BMC Housing Safety — Virtual Civic Environment

A walkable 3D municipal ward office lobby (Mumbai) for desktop browsers and Meta Quest Browser.
Student project for ISDI Mumbai. **Not an official BMC website.** The notices are sample content.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole application (HTML, CSS, JavaScript) |
| `vercel.json` | Minimal Vercel settings |
| `README.md` | This guide |

No npm, build step or backend. Three.js **0.170.0** loads from jsDelivr, so an internet connection is needed.

## Run locally (optional)

In this folder run `python -m http.server 8000`, then open `http://localhost:8000`.

## Upload to GitHub

1. Sign in at https://github.com and choose **New repository**.
2. Name it `bmc-vr-environment`, choose Public or Private, and create it.
3. On the empty repository page click **uploading an existing file**.
4. Drag in `index.html`, `README.md` and `vercel.json` (the files themselves, not the folder, so `index.html` is at the top level).
5. Click **Commit changes**.

## Deploy on Vercel

1. Sign in at https://vercel.com with **Continue with GitHub**.
2. Click **Add New… → Project** and **Import** `bmc-vr-environment`. If it is not listed, adjust the GitHub app permissions to allow that repository.
3. Set **Framework Preset** to **Other**. Leave Build Command and Output Directory empty, and Root Directory as `./`.
4. Click **Deploy**.
5. Open the project's main (production) domain, e.g. `https://your-project.vercel.app`. Use this link on the Quest; preview links may ask for a Vercel login.

To update later, upload the new `index.html` to GitHub; Vercel redeploys automatically.

## Desktop controls

| Action | Control |
|---|---|
| Start | **Start / Explore** |
| Walk | W A S D or arrow keys |
| Move faster | Shift |
| Look | Mouse (Esc releases the cursor; click-and-drag also works) |
| Interact | Left-click |
| Zoom | Scroll wheel |
| First / third person | F |
| Audio on / off | M, or the Audio button |

## Meta Quest controls

Open the Vercel HTTPS address in Meta Quest Browser and press **Enter VR**.

| Action | Control |
|---|---|
| Walk | Left thumbstick (relative to where you look) |
| Turn 30° | Right thumbstick left / right |
| Interact | Point the laser, pull the index trigger |
| Hand tracking | Point, then pinch thumb and index finger |

For hands, enable hand tracking in the headset settings and put the controllers down.
Hands can activate objects but cannot walk with a stick; use controllers for walking.
Set audio on or off before entering VR. Use a clear play space.

## The three interactions

1. **Entrance doors** (behind you at the start): select a door panel to open or close. When open you can step onto the porch.
2. **Notice board** (left wall): select a notice to read it; select **Close** or the same notice to dismiss it.
3. **Light switch** (front-right pillar): toggles day and evening lighting.

## Testing status

Checked: JavaScript syntax, a single pinned Three.js version, and application logic (movement, collisions,
interactions, simulated VR input) in headless Chromium using a **stand-in for Three.js**.

**Not yet checked:** real Three.js loading and rendering, visual appearance, frame rate, audio by ear,
and anything on a physical headset.

### Check after deploying

- [ ] Page loads and Start works; no errors in the browser console
- [ ] Lighting, shadows and signs look right
- [ ] Walk into walls, pillars, benches and counter
- [ ] Doors, all six notices, Close and the light switch respond
- [ ] Audio plays and the toggle works
- [ ] Quest: Enter VR, correct floor height, both thumbsticks, trigger, pinch
- [ ] Quest: movement feels smooth and comfortable

Controller models are downloaded by Three.js from jsDelivr; a simple placeholder shows if that fails.
