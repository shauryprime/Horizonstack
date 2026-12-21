# HorizonStack

**Learn. Build. Explore. Innovate.**

An India-focused web platform uniting **Computer Science, AI/ML, Space Technology, Maritime Geostrategy, Careers, and Live Spaceflight News** — designed to grow with engineering students from 1st year through 4th year.

- **Live Website:** [https://horizonstack.vercel.app](https://horizonstack.vercel.app)
- **Founder & CEO:** Shaury Srivastava — B.Tech CSE (AIML)
- **Connect:** [LinkedIn](https://www.linkedin.com/in/shaury-srivastava-808583415/) · [GitHub](https://github.com/shauryprime)

## Key Modules

1. **Home** — Platform overview, verified open standards, featured interactive experiences, founder profile, and FAQ.
2. **Launchpad** — 4-year interactive engineering roadmap (1st–4th year), 6-skill progress tracker, and SIH / iDEX Hackathon Project Studio.
3. **Space** — Simulated CelesTrak + SGP4 ground-track visualizer (`Leaflet`), 10-mission catalogue with interactive dossiers, LEO vs GEO vs L1/L2 orbit guide, and India's Space Milestones timeline.
4. **Maritime** — Interactive ArcGIS satellite chokepoint map covering 8 official U.S. EIA oil transit chokepoints, Suez vs Cape route calculator, Chart.js analytics, and submarine fiber-optic cable overview.
5. **AI Lab** — Before/After satellite change detection slider, browser-based Sobel edge detection lab, AIS odd-ship detection radar demo, orbit velocity calculator, and 4-stage ML pipeline explorer.
6. **Careers** — 6 strategic tech career tracks, honest 3-template printable Resume Builder (PDF), 6 project blueprints, and 4 Indian NewSpace startup spotlights.
7. **News** — Live spaceflight news feed powered by the Spaceflight News API v4.

## Authentication, Privacy & Settings

- **Public Preview + Login to Save** — Visitors can freely explore all modules; signing in saves personal Launchpad milestones, skill progress, hackathon briefs, and resume data privately.
- **Sign-In Options** — Email/Password and **Continue with Google** via Supabase Auth.
- **Data Isolation** — Protected with Supabase Row Level Security (RLS) so each student's data stays private to their account.
- **Customization (Settings)** — Light/Dark theme, English/Hindi switch, text size, reduced motion, 4 accent color presets, default start page, and JSON backup export/import.

## Verified Public Data Sources

- [Spaceflight News API v4](https://api.spaceflightnewsapi.net/v4/articles/?limit=9)
- [U.S. EIA World Oil Transit Chokepoints](https://www.eia.gov/international/content/analysis/special_topics/World_Oil_Transit_Chokepoints/)
- [Submarine Cable Map](https://www.submarinecablemap.com/)
- Official mission pages from ISRO, ISSDC, MOSDAC, eoPortal, and NASA.

## Tech Stack

- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript, Leaflet, Chart.js, Lucide Icons
- **Backend / Auth / Cloud Sync:** Supabase (Auth + PostgreSQL + Row Level Security)
- **Hosting:** Vercel (auto-deployed from GitHub `main` branch)

> Note: Educational simulations (such as the CelesTrak + SGP4 ground-track preview and satellite change slider) are clearly labeled inside the app.

## License

Copyright © 2026 Shaury Srivastava. All rights reserved.
