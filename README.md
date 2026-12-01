# Neon Snake

A neon arcade take on classic snake, built as an installable Progressive Web App (PWA). Works on phones, tablets and desktop, and plays offline once installed.

## How to play

- **Phone / tablet:** swipe anywhere on the play area to steer. Tap **D-pad** to show on-screen arrows instead.
- **Desktop:** arrow keys or WASD to steer, Space / P / Esc to pause.
- Eat the glowing orbs to grow. Every orb makes the snake a little faster (speed 1–10).
- Hitting a wall or your own tail ends the run. Your best score is saved on the device.

## Install it as an app

- **Android / Chrome / Edge:** tap the **Install** button in the game, or use the browser menu → *Install app*.
- **iPhone / iPad (Safari):** Share → *Add to Home Screen*.

## Project layout

```
index.html             the whole game (HTML, CSS, JS in one file)
manifest.webmanifest   PWA manifest: name, colours, icons
sw.js                  service worker for offline play
icons/                 app icon (SVG source + PNG sizes, maskable variant)
vercel.json            Vercel headers for the service worker and manifest
```

No build step and no dependencies: it is plain static files.

## Deploy to Vercel

1. In Vercel, choose **Add New → Project** and import this GitHub repo.
2. Framework preset: **Other**. Leave the build command and output directory empty.
3. Deploy. Every push to `main` redeploys automatically.

Or from the command line: `npx vercel --prod` in this folder.

## Run locally

Service workers need `http://localhost` or HTTPS, so serve the folder rather than opening the file directly:

```
npx serve .
# or
python3 -m http.server 8000
```

## Updating the game

When you change `index.html` or the icons, bump `VERSION` in `sw.js` (e.g. `neon-snake-v2`) so installed copies pick up the new files.

## Editing the icon

`icons/icon.svg` is the source. To regenerate the PNGs (needs `librsvg`):

```
cd icons
for s in 512 192; do rsvg-convert -w $s -h $s icon.svg -o icon-$s.png; done
rsvg-convert -w 180 -h 180 icon.svg -o apple-touch-icon.png
rsvg-convert -w 32 -h 32 icon.svg -o favicon-32.png
cp icon-512.png maskable-512.png
```

The artwork stays inside the central 80% safe zone, so the same image works as a maskable icon.
