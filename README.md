# UFies — the User Friendly archive

A fan preservation archive of the **User Friendly** web comic by **J.D. “Illiad” Frazer**, originally published from **17 November 1997 to 30 April 2013**.

**Live site:** <https://wzot.github.io/ufies/>

![Archive period](https://img.shields.io/badge/strips%20archived-1997%E2%80%932013-46e06c) ![Static site](https://img.shields.io/badge/backend-none-46e06c)

## What's here

- **5,602 strips** rescued from a CBZ archive tape.
- **Zero-backend static site** — hosted on GitHub Pages. Search runs entirely in the browser.
- **Reader** with keyboard navigation (`←` `→` `Home` `End` `R`), touch swipe, and image preloading for instant flipping.
- **Interactive timeline scrubber** spanning Nov 1997 – Apr 2013; click anywhere to jump to a date.
- **Full-text caption search** across the archive (OCR text pre-indexed in `captions.json`, ~1.9 MB).
- **Date jump** (snaps to the next published strip if that day had none) and **“on this day”**.
- **Reading bookmark** stored in a cookie — save a position and jump back to it later.
- **Permalinks** via URL hash: `https://wzot.github.io/ufies/#20030514` links straight to that strip.
- **About & credit card** explaining the strip's background (Columbia Internet, Stef, Greg, Pitr, and the Dust Puppy).

## Known gap in the source archive

35 strips between **2008-05-05 and 2008-06-08** (plus the surrounding file corruption) were physically unrecoverable from the CBZ file itself. Those dates are absent from `manifest.json` and flagged on the site as “lost transmissions”. A few strips also had no OCR-readable text.

## Running locally

```bash
cd site        # or this repo's root if cloned directly
node server.mjs --port 7100
```

Any static file server works (`python3 -m http.server`, `npx serve`, etc.) — `server.mjs` is only a small local dev convenience with immutable caching for GIFs.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire reader app (HTML, CSS, JS inline) |
| `manifest.json` | Ordered list of available strip dates and known missing days |
| `captions.json` | OCR-extracted captions per strip for client-side search |
| `comics/YYYYMMDD.gif` | The comic strips |

## Copyright

All User Friendly comic strips and artwork are © **J.D. “Illiad” Frazer** (1997–2013). The original publication site, `userfriendly.org`, is no longer online. UFies is an unofficial, non-commercial fan archive created so the strips remain accessible. Please support the artist's legacy and let me know if there are any concerns.
