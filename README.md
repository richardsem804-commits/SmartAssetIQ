# SmartAssetIQ

Asset register, QR-tag tracking, procurement workflow and repair-or-replace insights, in a static site with no build step and no backend.

## What's inside

| Page | What it does |
|---|---|
| **Home** | Landing page with an interactive "scan an asset tag" demo, plus Log in / Get started / Book a demo. |
| **Pro Dashboard** | Asset register, people, vendors, QR tag generation and camera scanning, CSV/Excel/Word/PDF import, and the full procurement chain (requisitions → RFQs → quotations → supplier selection → purchase orders → GRNs), plus reports and audit log. |
| **AI Insights Hub** | Scores every asset (urgency, NPV, IRR, payback, risk, priority) and shows how the engine reaches its recommendations. |
| **Admin** | Visible only to the admin login. Lists demo/sign-up requests. |

## Project structure

```
smart-asset-iq/
├── index.html        App shell: top nav and the page frame
├── style.css         Shell styles (nav bar, account menu)
├── script.js         Shell logic + the four pages (each loaded into its own iframe)
├── assets/
│   ├── logo.png
│   └── icons/        favicon and touch icons
├── README.md
└── .gitignore
```

Each page is stored in `script.js` as a self-contained HTML document and loaded into an iframe, so the pages' styles and scripts can't clash. Because they are same-origin, they share `localStorage`: assets added on the Pro Dashboard show up in the AI Insights Hub automatically.

## Run locally

Use a local web server (opening `index.html` straight from disk can break `localStorage` in some browsers):

```bash
cd smart-asset-iq
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a repository (for example `smart-asset-iq`) and push these files to the `main` branch.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/smart-asset-iq/`.

All paths are relative, so it works from a project subfolder like this without changes.

## Things to know

- **Data lives in the browser.** Everything (assets, accounts, requests) is stored in each visitor's `localStorage`. Nothing is sent to a server, and nothing is shared between users or devices.
- **Logins are demo-only.** Accounts and the admin passcode are checked in client-side code, and the admin email is visible in `script.js`. Don't reuse real passwords, and don't treat the Admin page as secured.
- **The AI advisor falls back to a local answer on GitHub Pages.** The "Ask the fleet advisor" box calls the Anthropic API, which needs a key that must never be put in client-side code. Without one, the page shows its built-in local summary instead. To enable real AI answers, route the request through a small backend or serverless function that holds the key.
- **External libraries load from a CDN** (SheetJS, PDF.js, Mammoth for file import) and **fonts from Google Fonts**, so those features need an internet connection.
