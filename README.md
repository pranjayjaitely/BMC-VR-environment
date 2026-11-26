# BMC Housing Safety — VR kiosk environment

This is the **top-level Vercel deployment** for the BMC Housing Safety immersive kiosk prototype.

## Files
- `index.html` — 3D municipal ward office environment, kiosk model loader, and WebXR controls.
- `kiosk-interface.html` — the actual BMC Housing Safety website rendered on the physical kiosk touchscreen.
- `assets/BMC_Safety_Kiosk_Assembly.obj` — Fusion 360 kiosk geometry.
- `assets/BMC_Safety_Kiosk_Assembly.mtl` — kiosk material definitions.
- `vercel.json` — Vercel static hosting settings.

## Run locally
Serve this folder over HTTP (do not open `index.html` directly):
```bash
python -m http.server 8000
``
Then open `http://localhost:8000`.

Three.js and its addons are loaded from jsDelivr, so an internet connection is required.

## Deploy
The Vercel project must use:
- Root Directory: `./` (repository root)
- Framework Preset: Other
- Build Command: empty
- Output Directory: empty (or `.` if Vercel requires a value)

The entry page is the repository-root `index.html`. Do not set Vercel's Root Directory to `BMC_VR_Kiosk_Integrated`.

## Controls
Desktop: WASD / arrows to walk, mouse to look, click to interact.
Meta Quest: open the HTTPS deployment in Quest Browser, choose Enter VR, use the left stick to walk, right stick to snap-turn, and point + trigger to interact with the touchscreen.

## Known limitation
The website's embedded external map iframe cannot be painted into the in-world HTML mesh; the kiosk screen displays an explicit map fallback instead. The prototype does not connect to BMC systems or create real service requests.

## Testing status
The integration code and static file paths are deployed as a static site. It still requires real browser visual testing and Meta Quest hardware testing. Do not treat it as headset-verified until those checks have been performed.
