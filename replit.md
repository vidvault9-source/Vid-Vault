# CreatixHub

A world-class premium digital marketplace for templates and digital assets — dark futuristic UI with glassmorphism, purple/blue gradients, and Poppins + Space Grotesk fonts.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/creatixhub run dev` — run the frontend (port 23460)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/scripts run seed` — seed the database with sample data
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind CSS v4, Framer Motion, Recharts, Wouter
- API: Express 5 + pino logging
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec → React Query hooks + Zod schemas)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — API contract (source of truth)
- `lib/api-client-react/` — generated React Query hooks
- `lib/api-zod/` — generated Zod schemas
- `lib/db/src/schema/` — Drizzle ORM table definitions (6 tables)
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/creatixhub/src/` — React frontend
  - `pages/` — 18 pages (Home, Explore, Categories, ProductDetail, Cart, Wishlist, Blog, Seller, Admin, About, Contact, Pricing, Privacy, Terms, Refund)
  - `components/` — Navbar, Footer, ProductCard, StarRating, SkeletonCard
- `scripts/src/seed.ts` — database seeder (200 products, 10 categories, 6 blog posts)

## Architecture decisions

- Contract-first API: OpenAPI spec drives code generation for both React hooks and Zod schemas
- Dark mode forced permanently via `class="dark"` on `<html>` — no toggle needed
- Session-based cart/wishlist uses a simple "guest" session string (no auth required)
- All product list endpoints return `{ products, total }` for pagination
- Recharts used for Seller and Admin dashboards with custom purple/blue styling

## Product

CreatixHub is a digital marketplace with:
- **200 premium products** across 10 categories (Website Templates, App UI Kits, Logo Templates, Social Media, YouTube Thumbnails, Instagram Post Packs, Banner Templates, CV Templates, AI Prompt Bundles, Islamic Design Packs)
- Full **Explore** page with search, category filters, sort, and pagination
- **Product detail** pages with image gallery, features list, reviews, and related products
- **Cart** and **Wishlist** with persistent session storage
- **Seller Dashboard** with revenue charts, sales trends, and product management
- **Admin Panel** with marketplace analytics, category breakdown pie chart, and pending approvals
- **Blog** with 6 in-depth articles on design trends and tutorials
- **Pricing** page with 3 tiers (Free, Creator $29/mo, Agency $99/mo)

## User preferences

- Dark futuristic UI: #0D0D0D background, #7C3AED purple, #2563EB blue
- Poppins for headings/display text, Space Grotesk for body
- Glassmorphism effects, gradient borders, purple glow shadows
- Smooth Framer Motion animations throughout

## Gotchas

- Always run `pnpm --filter @workspace/db run push` before `seed` after schema changes
- API routes for reviews use `{ mergeParams: true }` on the Router — registered under `/products/:id/reviews`
- `@workspace/db` must be added as a `workspace:*` dependency in any package that imports it
- Seed script is idempotent (uses `onConflictDoUpdate`)

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
