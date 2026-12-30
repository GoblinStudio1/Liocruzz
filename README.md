<div align="center">
  <img src="./goblin-project-logo.svg" alt="Liocruzz — classifieds marketplace" width="608">

  **A simple way to discover, advertise and manage local listings.**

  `HTML` · `CSS` · `Vanilla JavaScript` · `English / Kiswahili`

  **Development prototype · Browser-local demo**
</div>

---

## Overview

Liocruzz is a single-page classifieds marketplace prototype. It brings listing discovery, seller tools and an administration workspace together in one responsive interface. The existing implementation is entirely client-side and stores demonstration records on the current browser.

## Experience

| Area | Implemented in the current prototype |
| --- | --- |
| Discover | Search, category and price filters, featured and recently viewed listings |
| Listings | Product detail, favourites, seller contact links, sharing and reporting |
| Seller workspace | Local account registration and sign-in, create/edit listings, photos, profile, saved items, messages and notifications |
| Administration | Local moderation, category management, user status, featured placement, payment-record simulation, reports, CSV export and settings |
| Accessibility & appearance | Responsive layouts, English/Kiswahili copy, light/dark themes |

These are demonstrated interface workflows, not connected marketplace services. Listings, account details, messages, notifications and payment records are simulated in the browser. No real payment processing, server-side account verification or shared data synchronization is implemented.

## Run locally

A modern browser and Python 3 are sufficient for a local static preview. No package installation or database configuration is required.

From the repository root:

```bash
python3 -m http.server 8080 --directory public
```

Open [http://localhost:8080](http://localhost:8080). Use fictional details only. The browser may load the interface font from Google Fonts if an internet connection is available. Avoid clicking seller phone/WhatsApp links during a demo.

## Repository layout

```text
.
├── public/
│   └── index.html          # HTML, styling and application logic
├── docs/
│   └── brand/              # Project and studio identity
└── README.md
```

## Architecture and deployment

The present prototype uses hash-based navigation, inline JavaScript and localStorage. It can be served by a static HTTP server. There is no verified production deployment, backend API, database migration, payment integration or automated test suite in this repository.

Before a production launch, implement server-side authentication and authorization, secure hashed password storage, validated listing uploads, a persistent database, real moderation and messaging, and payment-provider integration with verified transaction records. Complete a security, privacy and accessibility review and add regression tests.

## Project status

- **Current:** interactive browser-local prototype.
- **Production:** not verified; do not use for real account credentials, private data or transactions.
- **License:** no license file is present in the source snapshot. Distribution terms remain to be confirmed by the owner.

---

<div align="center">
  <img src="./goblin-studio.webp" alt="Goblin Studio" width="52">

  **BUILT BY GOBLIN STUDIO**  
  From idea to production.
</div>
