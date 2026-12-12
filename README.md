# WebIDM

A browser-side download manager UI in a single HTML file. Arabic first, with an English toggle, RTL layout, and dark and light themes.

Live: https://mounirhassan.github.io/M-idm/

## What it is

One `index.html`, about 165 KB. No build step and nothing to install. Tailwind loads from its CDN.

## How it works

- A URL is probed with a ranged `GET` (`Range: bytes=0-0`), with a `HEAD` request as a fallback.
- When the server proves it honours ranges and exposes the real byte length, the file is fetched as up to 16 parallel `Range` requests. Each part reports its own progress, the parts are stitched into a Blob in order, and the Blob is saved through a download link.
- When ranges cannot be trusted, or the response is compressed, the file is downloaded as one stream and the size comes from the bytes actually received.
- Download history is kept in `localStorage`.

## What works

- Real downloads of CORS-enabled files, single stream or parallel.
- Per-part progress map, speed, ETA, and a live speed chart.
- Pause and resume while the tab is open, when the server honours `Range`.
- Arabic and English UI, RTL layout, dark and light themes.
- Download history, filtering and search.

## Limits

- **Direct file links only.** The URL must point at the file itself; a YouTube or Facebook video page link downloads the page, not the video.
- **Compressed responses are single stream.** A gzip or brotli response reports the compressed length in `Content-Length` and `Content-Range`, while `fetch()` hands the page decoded bytes. Those files are downloaded as one stream and the finished size comes from the assembled Blob, so parallel mode is skipped for them.
- **Pause and resume need server support.** If the server ignores `Range`, the download restarts from zero instead of resuming.
- **Nothing survives a reload.** Download state lives in memory. History in `localStorage` is a record only; a reloaded entry cannot resume its file.
- **No proxy is bundled.** The settings field only prefixes a CORS proxy you run yourself, such as a Cloudflare Worker. Without one, only servers that send CORS headers work; the rest end in the CORS row with a direct-download button.
- **The 50 MB demo is simulated.** It animates a fake download and writes a small text report, not a real 50 MB file.
- **Tailwind CDN warning.** The page loads `cdn.tailwindcss.com`, so the console logs that it should not be used in production. That is expected here; a production build would compile Tailwind instead.
- Only tested in Chromium.

## Run it locally

Download `index.html` and open it, or serve the folder so `fetch()` behaves like it does on Pages:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Licence

MIT, 2026 Mounir Hassan. See [LICENSE](LICENSE).
