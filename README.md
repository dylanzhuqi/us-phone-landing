# US Phone Number Landing Page

High-conversion affiliate landing page for recommending US phone number services.

## Overview

A static, single-page site that compares 3 methods to get a US phone number:
- Virtual business number (OpenPhone)
- Second number app (Burner)
- US eSIM / travel SIM (Tello Mobile)

Built with pure HTML + CSS + JS, no frameworks, no backend.

## Quick Start

Open `index.html` in any browser. No build step required.

## Affiliate Links

Replace the following placeholders in `index.html` before deployment:

| Placeholder | Location | Brand |
|---|---|---|
| `{{AFF_LINK_1}}` | Line ~494 | OpenPhone |
| `{{AFF_LINK_2}}` | Line ~507 | Burner |
| `{{AFF_LINK_3}}` | Line ~520 | Tello Mobile |

## Deploy to Vercel

1. Push to GitHub
2. Import the repo on [Vercel](https://vercel.com)
3. Framework preset: **Other**
4. Build command: leave empty
5. Output directory: `.` (root)
6. Click **Deploy**

That's it — Vercel serves static HTML directly.

## Structure

```
us-phone-landing/
├── index.html          # Single-page site (HTML + CSS + JS)
└── README.md           # This file
```

## License

Private project.
