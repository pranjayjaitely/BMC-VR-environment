# BMC Housing Safety — Integrated WebXR Kiosk

This package combines the **existing virtual municipal lobby**, the uploaded Fusion 360 kiosk mesh, and the latest uploaded BMC Housing Safety website.

## Files

- `index.html` — existing WebXR lobby, retained and modified only to load the kiosk and touchscreen
- `kiosk-interface.html` — the latest website file supplied for the physical kiosk display
- `assets/BMC_Safety_Kiosk_Assembly.obj` — exported kiosk geometry
- `assets/BMC_Safety_Kiosk_Assembly.mtl` — exported kiosk materials
- `vercel.json` — original Vercel settings

No npm install or build step is used. Three.js 0.170.0 and its addons load from jsDelivr, so an internet connection is required.

## What was integrated

1. The uploaded OBJ is loaded with `MTLLoader` and `OBJLoader`.
2. The OBJ is treated as Z-up and scaled from centimetre-sized coordinates to metres (`0.01` scale), then rotated into Three.js Y-up. Its proportions are not stretched.
3. The kiosk is placed near the right side of the lobby, in front of the reception area, and added to the existing collision-footprint system.
4. The latest website body is mounted into the same document in a fixed 1024 × 576 px DOM viewport. Its CSS is scoped to the touchscreen wrapper so it does not restyle the lobby. Editable inputs and textareas are explicitly focused on click so the site's on-screen keyboard can receive input.
5. Three.js `HTMLMesh` paints that live DOM onto a plane aligned to the OBJ's `Active_Area_Cover_Glass` screen area. `InteractiveGroup` handles desktop pointer and VR controller events.
6. Controller trigger/click interaction is routed to the website screen; the left thumbstick scrolls the website when a controller laser is aimed at the screen. Otherwise, the existing left-stick locomotion remains unchanged.

### Model dimensions

The uploaded OBJ measures approximately **1.404 m high × 0.560 m wide × 0.452 m deep** after the centimetre-to-metre conversion. This differs from the earlier concept dimensions discussed (about 1.219 m × 0.610 m × 0.762 m). I preserved the exported model's proportions instead of stretching it to those earlier target dimensions. The MTL contains colour materials only; it does not reference separate texture images.

## Known limitations and things still to test

- The website's embedded OpenStreetMap iframes are replaced with a clear VR fallback message. Three.js `HTMLMesh` paints ordinary DOM, text, images and controls, but does not render a nested external iframe as a live map.
- The external Google Fonts and the Three.js CDN require internet access.
- The source project currently has no verified building coordinates, so no building pins are added.
- This integration has been syntax-checked and structurally inspected, but **has not been tested in a real browser with network access or on a Meta Quest headset**. The actual screen orientation/fit and controller click mapping must still be confirmed in the target browser/headset.
- Browser/OS permission prompts, speech output, SMS links, printing, external links and some browser-only features may behave differently when the interface is painted into HTMLMesh.

## Run locally

In this folder, run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a current desktop browser. Do not open `index.html` directly from the file system; ES modules and model fetches require a web server.

## Deploy to Vercel

Upload the contents of this folder to the repository root (so `index.html`, `kiosk-interface.html`, `assets/`, and `vercel.json` are at the top level). Import the repository into Vercel with Framework Preset **Other**, Root Directory `./`, and no build command. Open the production HTTPS URL in Meta Quest Browser.

## Controls

Existing lobby controls remain in place:

- Desktop: WASD/arrows to walk; mouse to look and click; Shift to move faster; F toggles first/third person; M toggles ambient audio.
- Quest: left stick walks (or scrolls when a pointer is aimed at the touchscreen); right stick snap-turns; point at the kiosk screen and press the trigger to interact; pinch support remains part of the existing hand-tracking setup.

## Original environment testing note

The source README stated that only JavaScript syntax and simulated application logic had been checked, while real rendering and headset use were not yet tested. This package does not upgrade that status; perform the checks above after deployment.
