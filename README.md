# ardena status page

Static status page for status.ardena.co.ke, hosted on Vercel apart from the main site and API.

- `index.html`: the page. `window.STATUS_API_BASE` sets where it reads `GET /api/v1/status?days=N`.
- `status.js`: fetches and renders, refreshing every 60 seconds.
- `status.css`: all styles; no dependency on the main site's stylesheet.

No build step. Deploy by importing this repo into Vercel (framework preset: Other) and adding the `status.ardena.co.ke` domain.
