# SiteCraft AI — Starter Website Template

A modern, responsive multi-page starter website template built for small-to-medium businesses. Designed to be customized quickly for any client — restaurants, retail shops, service providers, professional practices, and more.

## Features

- **Homepage** with hero section, about, services overview, contact preview, and CTA
- **Services page** with pricing tiers, feature breakdown, and process overview
- **Contact page** with form, contact info, FAQs, and budget selector
- **Mobile-responsive** design (works on phones, tablets, desktops)
- **Tailwind CSS** via CDN (no build step needed — just open the HTML files)
- **AI-generated sample images** to demonstrate visual quality
- **Clean, modern design** using Inter font and a blue brand color scheme
- **Smooth scroll** navigation and fade-in animations
- **Working contact forms** (demo mode — logs to console)

## Files

```
starter-template/
├── index.html              # Homepage
├── pages/
│   ├── services.html       # Services & pricing page
│   └── contact.html        # Contact page with form
├── images/
│   ├── hero-banner.jpg     # Hero section background
│   ├── about-us.jpg        # About section image
│   ├── service-icon-1.jpg  # Web Design icon
│   ├── service-icon-2.jpg  # Consulting icon
│   └── service-icon-3.jpg  # Marketing icon
└── README.md               # This file
```

## How to Customize for a Client

### 1. Replace placeholder text
Search for these strings across all HTML files and replace with the client's info:

| Placeholder | Where to replace |
|---|---|
| `Your Business` / `Your Business Name` | Business name |
| `SiteCraft` | Your agency/brand name (or keep as "SiteCraft") |
| `hello@yourbusiness.com` | Client email |
| `(555) 123-4567` | Client phone |
| `123 Main Street, Your City` | Client address |
| `Your City, ST 12345` | Full address |
| Service descriptions | Tailor to what the client actually offers |
| Pricing (`$499`, `$999`, `$1,999`) | Set your actual pricing |

### 2. Replace images
Generate new images using SiteCraft's image generation tools. Replace files in `/images/`:

- **`hero-banner.jpg`** — A professional photo related to the client's industry
- **`about-us.jpg`** — The client's storefront, team, or workspace
- **`service-icon-*.jpg`** — Custom icons or imagery for each service

To generate a hero image for a restaurant client:
```
generate_image prompt="Cozy restaurant interior with warm lighting, wooden tables, and happy customers dining" filename="/home/team/shared/starter-template/images/hero-banner.jpg" quality="medium" size="1536x1024"
```

### 3. Customize brand colors
The template uses a blue brand palette (`brand-50` through `brand-800`). To change it:

Open each HTML file and find the `tailwind.config` block. Change the `brand` colors. For example, for a green color scheme:
```js
colors: {
  brand: {
    50: '#f0fdf4',
    100: '#dcfce7',
    200: '#bbf7d0',
    500: '#22c55e',
    600: '#16a34a',
    700: '#15803d',
    800: '#166534',
  }
}
```

### 4. Adjust navigation
To add or remove pages, edit the nav section (both desktop and mobile menus) in every HTML file.

### 5. Connect the contact form
The contact form currently logs submissions to the browser console. To make it functional:
- Option A: Use a form backend service (like Formspree, Web3Forms, etc.)
- Option B: Set up a simple server endpoint at `/api/contact`
- Option C: Use the `mailto:` action (less recommended)

Example using Formspree:
```html
<form id="contact-form" action="https://formspree.io/f/yourFormId" method="POST">
```

### 6. Enable e-commerce / blog
For the Premium tier, you can extend the template with:
- A `pages/blog.html` for blog posts
- A `pages/shop.html` for e-commerce (integrate with Shopify, Stripe, etc.)

## Serving the Site Locally

Any static file server works. Example using Python:

```bash
cd /home/team/shared/starter-template
python3 -m http.server 3000
```

Or using Node:
```bash
npx serve /home/team/shared/starter-template -l 3000
```

## Deployment

The site is pure HTML/CSS/JS — deploy anywhere:
- **Netlify** — drag-and-drop the folder
- **Vercel** — just point to the repo
- **GitHub Pages** — push to a `docs/` folder or `gh-pages` branch
- **Any web server** — upload via FTP/SFTP

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). The Tailwind CDN requires JavaScript. For clients who want no-JS fallback, the template should be built with a Tailwind CLI build step (contact lead if needed).

---

*Built by SiteCraft AI Web Developer for the team's starter template library.*