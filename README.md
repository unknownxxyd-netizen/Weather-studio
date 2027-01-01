# Weather Studio — complete source archive

This repository contains the complete source snapshot from the live Cloudflare Worker **version 488**.

## Files

- `worker.js` — complete deployable Cloudflare Worker source, including all server routing and the embedded application.
- `index.html` — readable extraction of the complete HTML application served by `worker.js`, so the interface, styles, and client-side code can be browsed separately.

## Source provenance

- Worker: `weather-studio`
- Source version: `488`
- Source version ID: `0599edd6-2650-472b-bea0-7cc0c0ff63e0`
- Live deployment URL: https://weather-studio.fullstack-test-2026.workers.dev/

The HTML file is an extracted view of the response body; `worker.js` remains the authoritative complete Worker snapshot. The formatting workflow uses Prettier to expand code for reading; it does not minify or deploy anything.
