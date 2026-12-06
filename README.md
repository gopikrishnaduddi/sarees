# Taana · Six Yards in 3D

A scroll-through saree site in real-time 3D: a spool of zari, a working loom, six yards of flowing silk, a weave atlas and a studio where you pull and re-weave the cloth. It's a design concept, not a real store, and all prices and orders are samples.

## Run it

The page loads fonts and, as a fallback, three.js from a CDN, so serve the folder over HTTP rather than opening the file directly:

```
npx serve .
# or
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

It's a static site with no build step. Drop the folder on Vercel, Netlify, GitHub Pages or any static host.

## Files

- `index.html`: the whole site (styles, markup and script)
- `js/lib/three.min.js`: three.js r128 (MIT, see `three.LICENSE`); the page falls back to cdnjs if this file is missing
- `assets/film/`: where Higgsfield clips go

## Adding Higgsfield clips

Each camera flight between chapters has a slot. Put an MP4 in `assets/film/` and add its path to `FILM` near the top of the script in `index.html`:

```js
const FILM={spin:"assets/film/spin.mp4",weave:"",glide:"",turn:"",lift:"",home:""};
```

A clip in a slot plays over the 3D during that flight, with its position tied to the scroll. The suggested shots are written in a comment just above `FILM`. Keep each clip short (4 to 8 s), 16:9 and muted.

## Changing the brand

"Taana" is a placeholder name. Search `index.html` for `Taana` to replace it.
