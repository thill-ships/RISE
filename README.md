# RISE

Companion app for **RISE** (Review of Investments and Strategic Expenditures), University of Utah Health's front door for new strategic investments.

## Status

Clickable mockup only (Dec 2, 2026). All data lives in the browser's `localStorage`; nothing is shared between users yet.

## Files

| File | What it is |
|---|---|
| [`rise-app-mockup.html`](rise-app-mockup.html) | Self-contained working mockup. Open it in a browser. Source of truth for layout, copy and interaction. |
| [`RISE-app-build-spec.md`](RISE-app-build-spec.md) | Build spec: app structure, scoring logic, data model, what a real build needs, brand tokens, open decisions. |
| `assets/uofu-health-logo.svg` | U of U Health logo (extracted from the mockup). Confirm usage with Marketing and Communications before external use. |
| `assets/rise-hurdles-track.jpg` | Hurdle track illustration (extracted from the mockup). |

## Run it

Open `rise-app-mockup.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/rise-app-mockup.html.
