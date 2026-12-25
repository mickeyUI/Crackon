# Crackon — Google Flow Unlocker

![Manifest V3](https://img.shields.io/badge/Chrome-Manifest_V3-4285F4?logo=googlechrome&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Zero Telemetry](https://img.shields.io/badge/Telemetry-None-10B981)

A lightweight, 100% free Chrome extension (Manifest V3) that unlocks **Google Flow** (`flow.google.com`) in unsupported regions by intercepting and modifying the client-side region eligibility response before the Angular app reads it.

---

## Why This Exists

Google Flow restricts access based on regional availability and redirects unsupported users to `/unsupported-country`. Existing commercial extensions often require subscriptions, trial timers, or remote license validation.

**Crackon** runs entirely locally in your browser with:

- **Zero remote telemetry or license checks**
- **No background service workers**
- **No paid subscriptions or timers**
- **Pure Manifest V3** injecting at `document_start` in the `MAIN` execution world

---

## How It Works

1. Injects `engine.js` into `https://flow.google.com/*` in the page's `MAIN` execution world at `document_start`.
2. Intercepts Google's internal `batchexecute` RPC (`cPZSdc`).
3. Updates the region eligibility flag (`index 30`) from `false` to `true` without corrupting response framing.
4. Recalculates chunk byte-length headers so the Angular client accepts the modified response cleanly.
5. Automatically redirects away from `/unsupported-country` if encountered.

---

## Project Structure

```text
Crackon/
├── assets/
│   ├── icon.png
│   ├── icon-16.png
│   ├── icon-32.png
│   ├── icon-48.png
│   └── icon-128.png
├── engine.js           # MAIN-world RPC interceptor and eligibility patcher
├── manifest.json       # Chrome Manifest V3 definition
├── popup.html          # Extension popup UI
├── popup.css           # Popup styles
├── popup.js            # Popup behavior
└── README.md
```

---

## Installation (Chrome / Brave / Edge)

1. Clone or download this repository:
   ```bash
   git clone https://github.com/mickeyUI/Crackon.git
   ```
2. Open your browser and navigate to:
   ```text
   chrome://extensions/
   ```
3. Enable **Developer mode** (toggle in the top-right corner).
4. Click **Load unpacked**.
5. Select the `Crackon` folder (the directory containing `manifest.json`).
6. Navigate to [https://flow.google.com/](https://flow.google.com/).

---

## Disclaimer

This project is intended for educational and personal interoperability purposes. It modifies only client-side responses in your own browser; upstream changes to Google Flow's RPC schema may require updating `engine.js`.

---

## License

License not yet specified.
