# Global Trend Radar — Public

The public version of **Trend Radar by [Trend Tracker Live](https://www.trendtrackerlive.com)** — discover what the world is searching: current search trends, news and popular topics across 15 countries, from free public sources.

**Live page:** https://trendtrackerlivecom.github.io/trend-radar/

## How it works

A static page (no build step). `index.html` + `style.css` + `app.js` render the dashboard, and `config.js` points to the data API:

```js
window.RADAR_API = 'https://global-trend-radar-v5-api.global-trend-radar.workers.dev';
```

The page runs in public mode (`<body class="public">`), which shows the trend lists without the internal workspace panels (source health, SEO research, export).

## Run locally

Serve the folder with any static server, e.g. `python3 -m http.server`, and open it in a browser. Data loads live from the API above.

## Notes

Radar scores combine source position and country coverage. They are discovery signals, not measured global search volumes. Google Trends feed order is used as source rank; Wikipedia covers English-language global pageviews.
