# VÉLORE: cinematic fashion storefront and admin (frontend demo)

A complete, frontend-only fashion e-commerce experience built with Next.js (App Router), TypeScript, Tailwind CSS v4, Framer Motion, Zustand, React Hook Form + Zod, Lucide icons and Recharts.

There is **no backend**. Catalogue, orders, customers, content and settings are seeded from typed files in `src/data` and persisted to `localStorage`. Authentication, payments, emails and fulfilment are simulated and labelled as demo functionality throughout the UI.

## Run it

```bash
npm install
npm run dev        # http://localhost:3000
npm run build && npm start
npm run lint
```

## Demo credentials

| Area | Email | Password |
| --- | --- | --- |
| Customer account (`/account/login`) | `nusrat.jahan@velore.demo` | `velore123` |
| Admin (`/admin/login`) | `admin@velore.demo` | `admin123` |

Promo codes: `VELOR10`, `WELCOME15` (orders over ৳5,000), `STUDIO500`, `NOCTURNE1500` (orders over ৳15,000). `EID25` is inactive, to demonstrate validation.

Admin route protection works at the UI level only (the session is a localStorage flag). It is not production security.

## What's inside

**Storefront** (`src/app/(store)`): cinematic homepage with six independent films (hero, men/women panels, seasonal film, editorial film, product hover previews, campaign banner), shop with URL-synced filters, sorting, grid controls and a mobile filter sheet, collections, product detail (gallery with film, variant validation, size guide, reviews, related and recently viewed), search overlay and search page, cart drawer and cart page with promo codes, a validated checkout with Bangladesh districts and simulated payments, order confirmation, customer account (profile, address book, order history and detail, wishlist), journal, about, contact, FAQ, policies, size guide and 404.

**Admin** (`src/app/admin`): dashboard with KPIs and charts, products (CRUD, duplicate, bulk status, CSV), categories, collections (campaign image/video, product picker), inventory (adjustments with history), orders (status workflow, cancel confirmation, printable summary), customers, discounts (with a code tester), homepage content editor, journal editor with preview, review moderation, newsletter (CSV export), reports and settings (currency formatting, shipping, demo tax, stock threshold, light/dark/system theme, reset demo data).

Admin edits write to the shared store (`src/store/data-store.ts`), so the storefront reflects them immediately.

## Structure

```
src/
  app/(store)/     customer routes, sharing the cinematic header and footer
  app/admin/       admin login + (panel) routes behind the demo guard
  components/      ui, layout, navigation, hero, video-sections, products, cart,
                   checkout, account, journal, content, forms, charts, admin
  data/            typed seed data (28 products, 6 categories, 5 collections,
                   24 orders, 15 customers, 15 reviews, 8 articles, 12 subscribers,
                   5 discounts, 120 days of analytics)
  hooks/ lib/ store/ types/
```

## Media

Product and editorial photography is served from the Unsplash CDN. Campaign films stream from Coverr and Mixkit (free licences; only non-watermarked clips are used). Every film has a local poster in `public/media/posters` that shows before playback and serves as the fallback. Films play muted and looped only while visible, use lighter sources on mobile, and fall back to the poster for reduced-motion or Save-Data users. Any image or video can be swapped from the admin.

## Notes

- `cacheComponents` is intentionally disabled in `next.config.ts`. The app is driven by client state, and Activity-preserved routes would keep hidden pages (and their videos) alive between navigations.
- Prices default to BDT (৳). The symbol, position and digit grouping are configurable in admin settings.
