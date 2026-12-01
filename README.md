# Mend It Appliance

A one-page marketing site for a local appliance-repair business, built with React, TypeScript and styled-components (August 2025). It is a separate React version, not the code behind the live menditappliance.com; see [Relationship to the live site](#relationship-to-the-live-site).

![Mend It Appliance home page](docs/screenshot.jpg)

## What it includes

- Header with a click-to-call button
- "What we repair" grid (refrigerators, washing machines, microwaves, dryers, dishwashers, other appliances)
- Warranty, opening hours and service-area sections, with a map preview
- Contact section (phone and email links)
- Light and dark theme toggle

## Stack

React 19, TypeScript, Vite, styled-components, lucide-react icons.

## Run it locally

```bash
npm install
npm run dev
npm run build
```

## Relationship to the live site

I built the website for this business. This repository is **a separate React version** of that site (four commits, 3 to 5 August 2025). It is **not the source of the site that is live today** at menditappliance.com: that site is a different implementation (static HTML and JavaScript served from a PHP host, with its own copy and structure) and is not built from this code. The business name, phone number and email in this repository are the business's own public contact details.

Author: [Edgar Voskanayan](https://edgar-voskanayan-portfolio.netlify.app)
