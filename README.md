# Rassvero

## Official Launch Documentation — New Year 2027

Rassvero is an emerging luxury lifestyle and curated e-commerce house scheduled to launch globally on January 1, 2027 (00:00:00 IST). This repository contains the standalone, high-performance web pre-launch showcase and VIP access infrastructure.

---

## 1. Project Overview

The Rassvero web application is engineered as a lightweight, dependency-free, responsive single-page platform. It serves three primary objectives prior to full catalogue activation:

1. **Brand Identity Presentation**: Showcases Rassvero's signature solid perfume formulations, horology calibres, and leather craftsmanship using high-precision automotive-grade specifications.
2. **Customer Lead Acquisition**: Facilitates private waitlist registration with automated voucher assignment (`NEWYEAR2027`) for Day 1 checkout privileges.
3. **Launch Countdown & Tracking**: Provides real-time synchronization toward the inaugural global launch milestone.

---

## 2. Technical Stack and Architecture

- **Markup**: Semantic HTML5 (W3C compliant, mobile-first structure).
- **Styling**: Standard CSS3 with CSS Variables, Flexbox, CSS Grid, and custom media queries.
- **Scripting**: Native ECMAScript (Vanilla JavaScript) with zero third-party framework dependencies.
- **Typography**: 
  - Primary Display: Cormorant Garamond & Playfair Display (Editorial Serif)
  - Interface & Body: Plus Jakarta Sans (Geometric Sans-Serif)
  - Numerals & Codes: Space Grotesk (Tabular Monospace)
- **Vector Icons**: Font Awesome 6 (Web Font CDN)
- **Storage**: Client-side `localStorage` for persistent session management and voucher retention.

---

## 3. Core Functional Modules

### 3.1 Synchronized Launch Countdown
The platform features an active countdown engine calibrated to January 1, 2027 at 00:00:00 Indian Standard Time (IST). It dynamically computes remaining intervals across days, hours, minutes, and seconds.

### 3.2 Curated Product Showcase
Features a 6-item inaugural fleet layout with single-line engineering specifications:
- **Solid Perfume — Santal Blanc**: Australian Sandalwood, Cardamom & Amber in Matte Aluminum Slide Compact.
- **Solid Perfume — Noir Vetiver**: Smoked Vetiver, Bergamot & Tonka in Gunmetal Titanium Magnetic Capsule.
- **Solid Perfume — Rose Cuir**: Damascena Rose & Tuscan Leather in Brushed Stainless Swivel Compact.
- **Chronographe Obsidian 40mm**: Swiss Automatic Movement housed in 316L Surgical Steel with Sapphire Crystal.
- **Verona Structured Briefcase**: Full-Grain Italian Calfskin with Brushed Palladium Hardware.
- **Milano Tailored Trench**: Double-Faced Cashmere and Virgin Wool with 100% Breathable Cupro Silk Lining.

### 3.3 VIP Pass & Allocation System
- Allows prospective customers to register email addresses for early drop access.
- Provides immediate generation of inaugural voucher code `NEWYEAR2027` (25% discount).
- Features client-side clipboard copy functionality with responsive toast notifications.

### 3.4 Official Verification & Social Links
- Official Facebook: https://www.facebook.com/profile.php?id=61596748181516
- Official Instagram: https://www.instagram.com/rassvero2026/
- Direct Inquiries: contact@rassvero.com

---

## 4. Directory Structure

```
Rassvero/
├── Dockerfile                     # Nginx Alpine container definition
├── docker-compose.yml             # Container orchestration config
├── nginx.conf                     # Custom Nginx performance & security config
├── .dockerignore                  # Docker build context exclusions
├── index.html                     # Primary pre-launch single-page application
├── assets/
│   └── images/
│       ├── og-image.jpg           # Standard 1200x630 Open Graph preview image (63 KB)
│       ├── og-square.jpg          # Square 600x600 preview image for WhatsApp (37 KB)
│       ├── og-image.png           # High-definition Open Graph graphic
│       ├── logo-clean.png         # High-resolution transparent brand mark (1171x196)
│       ├── logo-transparent.png   # Full-canvas transparent brand asset
│       └── logo.jpg               # Original raster brand image
├── README.md                      # Technical documentation
└── WhatsApp Image ... .jpeg       # Source image archive
```

---

## 5. Local Development and Deployment

### 5.1 Local Execution
Because the project relies entirely on native browser technologies, no compilation or build steps are required.

- **Direct Execution**: Open `index.html` in any modern web browser (Google Chrome, Microsoft Edge, Safari, Firefox).
- **HTTP Server (Python 3)**:
  ```bash
  python -m http.server 8000
  ```
  Access the site at `http://localhost:8000`.

- **HTTP Server (Node.js)**:
  ```bash
  npx serve .
  ```

### 5.2 Containerized Execution (Docker)

To build and run using Docker:

```bash
# Build the Docker image
docker build -t rassvero-coming-soon .

# Run container on port 80
docker run -d -p 80:80 --name rassvero_app rassvero-coming-soon
```

Using Docker Compose:

```bash
docker compose up -d
```

Access the application in your browser at `http://localhost`.

### 5.3 Production Hosting
The static directory can be deployed directly to any static web hosting provider:
- **Cloudflare Pages**: Connect repository and set root directory as `/`.
- **Vercel**: Deploy directory directly using `vercel deploy`.
- **Netlify**: Drag and drop the workspace folder or connect via Git.
- **GitHub Pages**: Enable Pages via the repository settings tab on the `main` branch.

---

## 6. Configuration Guide

- **Modifying Launch Date**: Update the target timestamp in `index.html` within the `runCountdown()` JavaScript function:
  ```javascript
  const targetTime = new Date('2027-01-01T00:00:00+05:30').getTime();
  ```
- **Modifying Voucher Code**: Search and update the string `NEWYEAR2027` in both the HTML template and the `copyCode()` function.
- **Updating Inquiries Email**: Replace `contact@rassvero.com` with the designated corporate inbox address.

---

## 7. License and Intellectual Property

Copyright 2026-2027 Rassvero Inc. All rights reserved.  
The brand name, logo mark, formulations, and layout designs are protected under applicable intellectual property laws.
