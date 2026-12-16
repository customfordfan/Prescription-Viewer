# Prescription Map Viewer

Static web app (no build step) for viewing shapefile prescriptions, soil samples and field boundaries.

- Drop `.shp` / `.dbf` / `.shx` / `.prj` files, or a `.zip` export, onto the page.
- Each prescription is a layer. Choose the field to colour by, filter by values (e.g. target type), and turn on value labels.
- Satellite imagery is the default. If it does not load, the map switches to a white background.
- Installable as an app (PWA). Works offline for the app itself; map imagery needs a connection.

## Run locally
Open `index.html` in Chrome or Edge, or serve the folder:
    python3 -m http.server 8000
then visit http://localhost:8000

## Publish on GitHub Pages
1. Create a new repository on GitHub (e.g. `prescription-viewer`).
2. From this folder:
       git init
       git add .
       git commit -m "Prescription map viewer"
       git branch -M main
       git remote add origin https://github.com/YOUR-USER/prescription-viewer.git
       git push -u origin main
3. On GitHub: Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Open the Pages URL. Installing the app and offline use require HTTPS, which GitHub Pages provides.

## Files
- `index.html` – the app
- `manifest.webmanifest` – PWA metadata
- `sw.js` – service worker (offline app shell; imagery is never cached)
- `icon-192.png`, `icon-512.png` – app icons
