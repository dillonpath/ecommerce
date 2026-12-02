# E-Commerce Admin Dashboard & API

A full-stack, multi-store e-commerce admin built with **Next.js 15 (App Router)**, **TypeScript**, **Prisma**, and **PostgreSQL**. Store owners sign in, create one or more stores, manage their catalog, track orders and revenue, and get a ready-made REST API for each store. Payments run through **Stripe Checkout**, and a signed webhook confirms each order.

This repo is the **backend and admin CMS**. The customer-facing shop that consumes its API lives in a separate repo: **[ecommerce-storefront](https://github.com/dillonpath/ecommerce-storefront)**.

<!-- Add a live demo link and screenshots here, e.g.:
**Live demo:** https://your-admin.vercel.app
![Dashboard](./docs/dashboard.png)
-->

---

## Highlights

- **Multi-tenant design.** One account can own many stores. Every store gets its own scoped API at `/api/{storeId}/…`, and a store switcher in the navbar moves between them.
- **Headless CMS architecture.** The admin is the single source of truth. Any frontend (the storefront here, or a mobile app) can consume the public `GET` endpoints, and each admin page shows the exact routes to copy.
- **Auth and authorization.** Clerk middleware protects every dashboard route. Write endpoints (`POST`/`PATCH`/`DELETE`) check that the signed-in user owns the store and return `401` or `403` otherwise. Read endpoints stay public so the storefront can use them.
- **End-to-end payments.** The storefront sends a cart to `/api/{storeId}/checkout`. The API creates an unpaid `Order`, opens a Stripe Checkout session with the order ID in its metadata, and returns the redirect URL. When payment completes, the Stripe webhook verifies the signature, marks the order paid, saves the shipping address and phone number, and archives the purchased products.
- **Sales analytics.** The overview page shows total revenue, number of sales, products in stock, and a month-by-month revenue bar chart (Recharts). All of it is computed in React Server Components straight from the database.
- **Polished admin UX.** Sortable, searchable data tables (TanStack Table), form validation with React Hook Form and Zod, Cloudinary image uploads, confirmation modals, toasts, and light/dark mode.

---

## Tech Stack

| Layer | Tools |
|---|---|
| Framework | Next.js 15 (App Router, Route Handlers, Server Components), React 19, TypeScript |
| Database | PostgreSQL, Prisma ORM |
| Auth | Clerk (`@clerk/nextjs` middleware and server helpers) |
| Payments | Stripe Checkout and Webhooks |
| Media | Cloudinary (`next-cloudinary` upload widget) |
| UI | Tailwind CSS v4, shadcn/ui on Radix primitives, lucide-react icons, next-themes |
| Forms & validation | React Hook Form, Zod |
| Tables & charts | TanStack Table, Recharts |
| Client state | Zustand |

---

## Architecture

```mermaid
flowchart LR
    subgraph Admin["Admin app (this repo)"]
        UI["Dashboard UI<br/>(Server + Client Components)"]
        API["REST API<br/>/api/{storeId}/*"]
        WH["/api/webhook"]
    end

    Owner(["Store owner"]) -->|Clerk sign-in| UI
    UI -->|axios, authenticated| API
    API --> DB[(PostgreSQL<br/>via Prisma)]
    UI --> DB

    Shop["Storefront<br/>(ecommerce-storefront)"] -->|public GET| API
    Shop -->|POST /checkout| API
    API -->|create session| Stripe[[Stripe Checkout]]
    Stripe -->|checkout.session.completed| WH
    WH -->|mark paid, archive products| DB
    UI -->|image upload| Cloud[[Cloudinary]]
```

### Checkout flow

1. The customer clicks **Checkout** in the storefront, which sends `{ productIds }` to `POST /api/{storeId}/checkout` (CORS-enabled).
2. The API loads the products, creates an `Order` with `isPaid: false`, and builds Stripe line items.
3. It creates a Stripe Checkout session that collects billing address and phone, stores `orderId` in the session metadata, and returns the session URL.
4. After payment, Stripe calls `POST /api/webhook`. The handler verifies the `Stripe-Signature` header, sets the order to paid, saves the address and phone, and archives the sold products so they leave the storefront.
5. Stripe sends the customer back to the storefront's `/cart?success=1`, where the cart is cleared.

---

## Data Model

```mermaid
erDiagram
    Store ||--o{ Billboard : has
    Store ||--o{ Category : has
    Store ||--o{ Size : has
    Store ||--o{ Color : has
    Store ||--o{ Product : has
    Store ||--o{ Order : has
    Billboard ||--o{ Category : "displayed on"
    Category ||--o{ Product : groups
    Size ||--o{ Product : describes
    Color ||--o{ Product : describes
    Product ||--o{ Image : "has (cascade delete)"
    Order ||--o{ OrderItem : contains
    Product ||--o{ OrderItem : "sold as"
```

| Model | Purpose |
|---|---|
| `Store` | A tenant, owned by a Clerk `userId` |
| `Billboard` | Hero banner (label and image) shown on the storefront home and category pages |
| `Category` | Product grouping, linked to a billboard |
| `Size` / `Color` | Filterable product attributes (colors store a hex value) |
| `Product` | Name, price (`Decimal`), `isFeatured`, `isArchived`, and relations |
| `Image` | Product images (Cloudinary URLs); deleted along with their product |
| `Order` / `OrderItem` | Orders with paid status, shipping address, and phone |

Every foreign key is indexed (`@@index`) to keep store-scoped queries fast.

---

## API Reference

All routes are scoped to a store. `GET` routes are public; everything else requires a Clerk session from the store's owner.

| Resource | Public | Owner only |
|---|---|---|
| Stores | | `POST /api/stores`, `PATCH`/`DELETE /api/stores/{storeId}` |
| Billboards | `GET /api/{storeId}/billboards[/{billboardId}]` | `POST`, `PATCH`, `DELETE` |
| Categories | `GET /api/{storeId}/categories[/{categoryId}]` (includes billboard) | `POST`, `PATCH`, `DELETE` |
| Sizes | `GET /api/{storeId}/sizes[/{sizeId}]` | `POST`, `PATCH`, `DELETE` |
| Colors | `GET /api/{storeId}/colors[/{colorId}]` | `POST`, `PATCH`, `DELETE` |
| Products | `GET /api/{storeId}/products[/{productId}]` | `POST`, `PATCH`, `DELETE` |
| Checkout | `POST /api/{storeId}/checkout` | |
| Stripe webhook | `POST /api/webhook` (verified by Stripe signature) | |

**Product filtering:** `GET /api/{storeId}/products` accepts `categoryId`, `sizeId`, `colorId`, and `isFeatured` query parameters. Archived products are always excluded, and results come newest first with images, category, size, and color included.

---

## Project Structure

```
├── actions/                 # Server-side analytics queries (revenue, sales, stock, monthly graph)
├── app/
│   ├── (auth)/              # Clerk sign-in / sign-up pages
│   ├── (root)/              # Onboarding: redirects to your first store or opens "create store"
│   ├── (dashboard)/[storeId]/
│   │   └── (routes)/        # Overview, billboards, categories, sizes, colors, products, orders, settings
│   └── api/                 # REST Route Handlers (stores, per-store resources, checkout, webhook)
├── components/
│   ├── ui/                  # shadcn/ui components plus data-table, image-upload, api-alert/api-list
│   ├── modals/              # Store-creation and delete-confirmation modals
│   └── navbar, store-switcher, main-nav, overview chart, theme toggle
├── hooks/                   # Zustand store-modal state, origin helper
├── lib/                     # Prisma client singleton, Stripe client, formatters
├── prisma/schema.prisma     # Database schema
├── providers/               # Theme, toast, and modal providers
└── middleware.ts            # Clerk route protection (public: /api/*, sign-in, sign-up)
```

Each resource page follows the same pattern: a **server component** fetches and formats the data, a **client component** renders the data table and API route list, and a **form component** (React Hook Form with Zod) handles create and edit at `/{resource}/{id}` (or `/new`).

---

## Running Locally

### Prerequisites
- Node.js 18+
- A PostgreSQL database (local, Neon, Supabase, and so on)
- Accounts for [Clerk](https://clerk.com), [Stripe](https://stripe.com), and [Cloudinary](https://cloudinary.com)

### 1. Install
```bash
git clone https://github.com/dillonpath/ecommerce.git
cd ecommerce
npm install          # also runs `prisma generate`
```

### 2. Environment variables
Create a `.env` file in the project root:

```env
# Database
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DB_NAME"

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Cloudinary (also create an unsigned upload preset named "ecommerceupload")
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=

# Stripe
STRIPE_API_KEY=
STRIPE_WEBHOOK_SECRET=

# Where Stripe sends customers after checkout
FRONTEND_STORE_URL=http://localhost:3001
```

### 3. Create the database schema
```bash
npx prisma db push
```

### 4. Run
```bash
npm run dev          # http://localhost:3000
```

### 5. Forward Stripe webhooks (for testing payments locally)
```bash
stripe listen --forward-to localhost:3000/api/webhook
```
Put the `whsec_…` secret that this prints into `STRIPE_WEBHOOK_SECRET`.

### 6. Connect the storefront
Open your store's **Settings** page and copy the `NEXT_PUBLIC_API_URL` value shown there (`http://localhost:3000/api/{storeId}`) into the [storefront](https://github.com/dillonpath/ecommerce-storefront)'s `.env`.

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

---

## Possible Next Steps

- Inventory quantities and per-item quantities in orders (right now each product is a single unit and is archived once sold)
- Pagination and server-side search for large catalogs
- Unit tests for the API route handlers and an end-to-end test of the checkout flow
- Order fulfillment statuses (shipped, delivered) and email receipts
