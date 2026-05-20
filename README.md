# TGFF — Gear For the Fearless

> Cloned from Framer staging site and rebranded.

## Source

- **Original URL:** https://magnificent-code-592514.framer.app
- **Cloned on:** 2026-05-20
- **Original Template:** MORAE — Shopiframe Template

## Rebranding

All instances of the original branding have been updated:

| Original | Replaced With |
|----------|---------------|
| MORAE | TGFF |
| Shopiframe | Gear For the Fearless |

## What's Included

This is a complete static clone of the Framer staging site, including:

- All HTML pages (Home, About, Contact, Privacy Policy, Terms & Conditions)
- All media assets (images, icons, favicons) from Framer's CDN
- All web fonts (Geist, Doto, Instrument Serif, Roboto Mono, and more)
- Inline CSS and JavaScript

## File Structure

```
.
├── index.html                  # Homepage
├── about.html                  # About page
├── contact.html                # Contact page
├── legal/
│   ├── privacy-policy.html     # Privacy Policy
│   └── terms-conditions.html   # Terms & Conditions
├── framerusercontent.com/      # Media assets (images, scripts, fonts)
├── fonts.gstatic.com/          # Web fonts
├── robots.txt
└── README.md
```

## How to View Locally

Open `index.html` in any modern web browser, or serve the folder with a local static server:

```bash
# Using Python
python3 -m http.server 8000

# Using Node.js (npx)
npx serve .

# Using PHP
php -S localhost:8000
```

Then visit http://localhost:8000

## Notes

- All external asset URLs (images, fonts, scripts) have been converted to relative local paths so the site works fully offline.
- Social media links (Instagram, X, YouTube, Facebook) remain as external URLs.
- Framer-specific editor and analytics scripts have been removed or left as external references where appropriate.
