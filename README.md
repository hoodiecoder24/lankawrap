# VehicleLanka FE Starter (Next.js + Tailwind)

A minimal, production-minded frontend starter for VehicleLanka using **Next.js App Router**, **TypeScript**, **Tailwind**, and a **Firebase-first** backend plan.

## Features
- App Router structure (Home, category pages, listing detail, add listing)
- Core components (Header, Footer, Hero, SearchBar, Filters, ListingCard, Map)
- Dummy data for instant browsing
- Leaflet map via dynamic import (OSM tiles)
- SEO scaffolding (sitemap)
- Clean, responsive Tailwind UI

## Getting Started

```bash
pnpm i   # or npm/yarn
pnpm dev
```

Open `http://localhost:3000`

## Where to connect Firebase later
- Auth pages/hooks
- Data adapter for `listings` feed
- Phone reveal & brief/message flows
- ISR revalidate endpoint (`/api/revalidate`) after writes

## Suggested next steps
1. Replace `DUMMY_LISTINGS` with Firestore-backed adapter.
2. Implement Add Listing wizard.
3. Add platform messaging & phone-reveal stub.
4. Add Admin routes behind RBAC.
5. Wire SEO metadata per category/city.

## License
MIT
