# Twelve Shichen — 十二时辰

A standalone cultural clock that maps the 24-hour day to the twelve traditional Chinese double hours. The complete application is contained in one HTML file and follows each visitor's local browser time.

## Features

- Maps each traditional `时辰` to its corresponding two-hour modern time range.
- Presents Chinese and English explanations in a responsive 2:3 composition.
- Uses a moving day halo and progress details to show the passage of time.
- Runs entirely in the browser without a backend or build step.

## Run locally

Open `twelve-shichen.html` directly in a modern browser, or serve this directory:

```bash
python3 -m http.server 8000
```

Then visit `http://127.0.0.1:8000/twelve-shichen.html`.

## Files

- `twelve-shichen.html` — standalone application with inline CSS and JavaScript.
- `AGENTS.md` — maintenance constraints and verification guidance.

## Privacy and runtime

The clock uses only the visitor's browser time and time zone. It has no backend, database, API key, analytics request, or external runtime dependency.

The design uses modern CSS features including container queries, `color-mix()`, and registered custom properties, so a current browser is recommended.
