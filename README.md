# DSCommerce — Frontend

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?logo=vercel)](https://dscommerce-frontend.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-38bdf8?logo=tailwindcss)](https://tailwindcss.com)

A modern, dark-themed e-commerce frontend built with **Next.js 16 App Router** and **Tailwind CSS v4**, fully integrated with a [Java Spring Boot REST API](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce).

---

## Screenshots

| Home | Catalog |
|------|---------|
| ![Home page](./public/screenshots/home.png) | ![Catalog page](./public/screenshots/catalog.png) |

---

## Architecture

```mermaid
graph TD
    User(["👤 User (Browser)"])

    subgraph Vercel["☁️ Vercel — Frontend"]
        Next["Next.js 16\nApp Router + TypeScript"]
    end

    subgraph Render["☁️ Render.com — Backend"]
        Spring["Spring Boot 3\nREST API + OAuth2"]
    end

    subgraph DB["🗄️ PostgreSQL"]
        Postgres["Relational Database\nUsers · Products · Orders"]
    end

    User -->|"HTTPS"| Next
    Next -->|"REST API calls\nAuthorization: Bearer JWT"| Spring
    Spring -->|"JPA / Hibernate"| Postgres

    style Vercel fill:#0d0d0d,stroke:#6366f1,color:#fff
    style Render fill:#0d0d0d,stroke:#10b981,color:#fff
    style DB fill:#0d0d0d,stroke:#f59e0b,color:#fff
```

### Authentication flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Next.js (Vercel)
    participant S as Spring Boot (Render)

    B->>N: POST /login (email + password)
    N->>S: POST /oauth2/token<br/>Authorization: Basic base64(clientId:secret)<br/>grant_type=password&username=...&password=...
    S-->>N: { access_token, expires_in }
    N-->>B: JWT stored in localStorage
    B->>N: GET /catalogo (any protected page)
    N->>S: GET /products<br/>Authorization: Bearer <JWT>
    S-->>N: SpringPage<ProductMinDTO>
    N-->>B: Rendered product grid
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4 |
| Auth | OAuth2 Password Grant + JWT (Spring Authorization Server) |
| State | React Context API + `localStorage` |
| HTTP | Native `fetch` with typed wrapper (`apiFetch`) |
| Backend | Spring Boot 3 on [Render.com](https://project-spring-boot-dscommerce.onrender.com) |
| Database | PostgreSQL (via Render managed database) |

---

## Features

- **Home** — landing page with hero, stats and CTA
- **Catalog** — paginated product grid with debounced name search (see *Known limitations*)
- **Product detail** — full page with image, price, description, categories and Add to Cart
- **Cart** — persisted in `localStorage`, quantity controls, subtotal per item and order total
- **Authentication** — JWT login via OAuth2 password grant, token decoded client-side for role extraction
- **Registration** — new account creation via `POST /users/register`
- **Password reset** — request a reset link by e-mail, then set a new password via tokenised link
- **User profile** — view and edit personal data (`GET` / `PUT /users/me`), plus the user's own order history
- **Order detail** — full order page with status badge, items, subtotals and total
- **Admin area** — protected by `ROLE_ADMIN`, guarded by a Client Component layout with sidebar
  - Product list with debounced search, pagination with ellipsis, delete confirmation modal
  - Create new product with category multi-select and image URL preview
  - Edit existing product (shared form component via discriminated union props)
  - Order list with text search and status filter

---

## Project Structure

```
src/app/
├── layout.tsx              # Root layout — Navbar + AuthProvider + CartProvider
├── page.tsx                # / — Hero landing page
├── catalogo/               # /catalogo — Product grid with search + filter
├── produto/[id]/           # /produto/:id — Product detail (Server Component)
├── cart/                   # /cart — Cart management + checkout
├── login/                  # /login — OAuth2 login form
├── register/               # /register — New account registration
├── profile/                # /profile — User profile view + edit + order history
├── orders/[id]/            # /orders/:id — Order detail (status, items, total)
├── esqueci-senha/          # /esqueci-senha — Request a password reset link
├── reset-password/         # /reset-password?token=... — Set a new password
├── admin/
│   ├── layout.tsx          # Auth guard — redirects non-admins to /login
│   ├── page.tsx            # Redirect → /admin/produtos
│   ├── produtos/
│   │   ├── page.tsx        # Product list (search, paginate, delete)
│   │   ├── ProductForm.tsx # Shared create/edit form (discriminated union props)
│   │   ├── novo/page.tsx   # Create product
│   │   └── [id]/editar/    # Edit product (Server Component fetches product)
│   └── pedidos/page.tsx    # Order list (search + status filter)
├── components/
│   ├── Navbar.tsx          # Sticky nav — cart badge, auth dropdown, admin link
│   ├── ProductCard.tsx     # Reusable product card
│   ├── AddToCartButton.tsx # Client Island for cart interaction
│   └── Providers.tsx       # AuthProvider + CartProvider wrapper
├── context/
│   ├── AuthContext.tsx     # JWT hydration, token decode, hydrated flag
│   └── CartContext.tsx     # Cart state + localStorage persistence
├── services/               # Typed API wrappers (one file per resource)
│   ├── authService.ts      # POST /oauth2/token
│   ├── productService.ts   # CRUD /products
│   ├── categoryService.ts  # GET /categories
│   ├── userService.ts      # GET + PUT /users/me, POST /users/register
│   └── orderService.ts     # Full CRUD /orders
├── lib/
│   ├── api.ts              # apiFetch wrapper + ApiError class
│   └── orderHistory.ts     # Per-user order IDs in localStorage (see note below)
└── types/
    └── index.ts            # All DTOs — mirrors Spring Boot backend exactly

src/styles/globals.css      # Global styles + Tailwind import (outside src/app/)
```

---

## Getting Started

### Prerequisites

- Node.js ≥ 22
- Running Spring Boot backend (local or Render.com)

### Install & run

```bash
git clone https://github.com/mateusribeirocampos/dscommerce-frontend.git
cd dscommerce-frontend
npm install
cp .env.example .env.local   # fill in the values
npm run dev                   # http://localhost:3000
```

### Environment variables

| Variable | Description | Development | Production |
|----------|-------------|-------------|------------|
| `NEXT_PUBLIC_API_URL` | Spring Boot API base URL | Optional fallback to `http://localhost:8080` | Required. Example: `https://project-spring-boot-dscommerce.onrender.com` |
| `NEXT_PUBLIC_OAUTH_CLIENT_ID` | OAuth2 client ID registered in Spring | `myclientid` | Required |
| `NEXT_PUBLIC_OAUTH_CLIENT_SECRET` | OAuth2 client secret | `myclientsecret` | Required |

> These values must match `CLIENT_ID` and `CLIENT_SECRET` on the Render backend.
> Variables prefixed with `NEXT_PUBLIC_` are **embedded at build time** and visible in the browser bundle.
> In Vercel, changing these variables requires a new deployment, because the browser bundle is rebuilt with the new values.

### Development accounts

The backend seed file (`import.sql`) creates two users for local testing:

| Account | Email | Password | Roles |
|---------|-------|----------|-------|
| Maria Brown | `maria@gmail.com` | `123456` | `ROLE_CLIENT` |
| Alex Green | `matcamp1981@gmail.com` | `123456` | `ROLE_ADMIN` + `ROLE_CLIENT` |

Use Alex's credentials to access the `/admin` area.

---

## API Integration

The frontend communicates with the Spring Boot backend through a typed service layer. All protected endpoints send `Authorization: Bearer <JWT>`.

| Service | Method | Endpoint | Auth |
|---------|--------|----------|------|
| `authService` | `POST` | `/oauth2/token` | Basic (clientId:secret) |
| `productService` | `GET` | `/products` | Public |
| `productService` | `GET` | `/products/{id}` | Public |
| `productService` | `POST` | `/products` | ROLE_ADMIN |
| `productService` | `PUT` | `/products/{id}` | ROLE_ADMIN |
| `productService` | `DELETE` | `/products/{id}` | ROLE_ADMIN |
| `categoryService` | `GET` | `/categories` | Public |
| `userService` | `POST` | `/users/register` | Public |
| `userService` | `GET` | `/users/me` | ROLE_CLIENT / ROLE_ADMIN |
| `userService` | `PUT` | `/users/me` | ROLE_CLIENT / ROLE_ADMIN |
| `orderService` | `POST` | `/orders` | ROLE_CLIENT |
| `orderService` | `GET` | `/orders/{id}` | ROLE_CLIENT / ROLE_ADMIN |
| `orderService` | `GET` | `/orders` | ROLE_ADMIN |
| `orderService` | `PUT` | `/orders/{id}` | ROLE_ADMIN |
| `orderService` | `DELETE` | `/orders/{id}` | ROLE_ADMIN |
| `authService` | `POST` | `/auth/forgot-password` | Public |
| `authService` | `POST` | `/auth/reset-password` | Public |

### Request handling

Every call except the token request goes through `apiFetch<T>` (`src/app/lib/api.ts`), which
prepends the base URL, sets JSON headers, attaches the Bearer token when given, aborts after
20 s via `AbortController`, and throws a typed `ApiError` carrying the HTTP status — so callers
can distinguish a 404 from a 401 without parsing messages.

### Why order history lives in `localStorage`

`GET /orders` is `ROLE_ADMIN` only, and the backend exposes no "list my orders" endpoint.
A client can read a single order through `GET /orders/{id}`, so `src/app/lib/orderHistory.ts`
records each order ID under the authenticated user's key at checkout, and `/profile` re-fetches
those orders individually. Replacing this with a real `GET /orders/me` endpoint on the backend
would be the proper fix.

---

## Known limitations

- **The category dropdown on `/catalogo` does not filter.** It is populated from
  `GET /categories`, but `selectedCategory` never reaches `getProducts()` and no client-side
  filtering is applied — only the name search and pagination are wired up. Making it work needs
  a `categoryId` parameter in `productService.getProducts()` and backend support for it.
- **Auth is client-side only.** The JWT lives in `localStorage` and `/admin` is guarded by a
  Client Component `useEffect` redirect. There is no middleware and no server-side session, so
  the guard is a UX convenience — the backend's `ROLE_ADMIN` checks are what actually protect data.
- **Order history is local.** See *Why order history lives in `localStorage`* above; clearing
  browser data loses the list, and orders placed on another device will not appear.

---

## Deployment

### Frontend — Vercel

1. Push to GitHub
2. Import the repo in [vercel.com/new](https://vercel.com/new)
3. Set environment variables in **Settings → Environment Variables**:

```bash
NEXT_PUBLIC_API_URL=https://project-spring-boot-dscommerce.onrender.com
NEXT_PUBLIC_OAUTH_CLIENT_ID=myclientid
NEXT_PUBLIC_OAUTH_CLIENT_SECRET=myclientsecret
```

4. Deploy → Vercel generates a stable branch URL (`-git-main-...vercel.app`)

### Why production no longer falls back to `localhost:8080`

This project previously used `http://localhost:8080` as a generic fallback for `NEXT_PUBLIC_API_URL`.
That was acceptable for local development, but it created a misleading failure mode in Vercel:

- if a production deployment was built without `NEXT_PUBLIC_API_URL`
- the frontend silently embedded `localhost:8080` into the browser bundle
- the catalog and product pages then failed in production while suggesting the backend should be running locally

To avoid masking configuration errors, the frontend now:

- keeps the `localhost:8080` fallback only in `development`
- requires `NEXT_PUBLIC_API_URL` in production builds
- shows the configured API base URL in error states instead of a fixed localhost message

This makes Vercel misconfiguration visible immediately and avoids serving a production bundle that behaves like a local-only build.

### Backend CORS — Render.com

After deploying the frontend, add the Vercel domain to the backend's `CORS_ORIGINS` environment variable on Render:

```
CORS_ORIGINS=https://your-app.vercel.app,https://your-app-git-main-...vercel.app,http://localhost:3000
```

The Spring Boot backend reads this via `@Value("${cors.origins}")` in `ResourceServerConfig.java` and passes it to `setAllowedOriginPatterns()`, which supports wildcards:

```
CORS_ORIGINS=https://*-mateusribeirocampos-projects.vercel.app,http://localhost:3000
```

---

## Scripts

```bash
npm run dev     # Development server — http://localhost:3000 (Webpack)
npm run build   # Production build (runs TypeScript check)
npm start       # Start production server
npm run lint    # ESLint
```

---

## Related

- [DSCommerce Backend](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce) — Spring Boot 3 · Spring Security · OAuth2 · PostgreSQL
- [Live Frontend](https://dscommerce-frontend.vercel.app) — deployed on Vercel
- [Live Backend API](https://project-spring-boot-dscommerce.onrender.com) — deployed on Render.com
