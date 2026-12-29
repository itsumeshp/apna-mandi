# Apna Mandi

A grocery storefront demo built with TanStack Start and React 19. It covers the full shopping flow, from browsing to order tracking, using a mock product catalog.

## Features

- **Browse:** search, categories, price, brand, colour and stock filters, sorting, pagination, and grid or list view
- **Cart:** drawer and full cart page, saved in the browser
- **Wishlist:** saved in the browser
- **Checkout:** address validation, delivery slots, and UPI, card or cash on delivery options
- **Orders:** order history and an order tracking page
- **Server-side rendering:** with a fallback error page if rendering fails

## Tech stack

TanStack Start, TanStack Router, React 19, TypeScript, Tailwind CSS v4, Radix UI, Zod and Vite.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
git clone https://github.com/itsumeshp/apna-mandi.git
cd apna-mandi
npm install
npm run dev
```

Open http://localhost:8080.

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the build |
| `npm run lint` | Run ESLint |
| `npm run format` | Format with Prettier |

## Project structure

```text
src/
  components/   Storefront UI
  hooks/        Shared hooks, including saved browser state
  lib/          Cart, wishlist and mock catalog
  routes/       File-based pages
  server.ts     Server entry with error handling
```

## Current limits

This is a frontend demo. There is no backend, login or real payment. Placing an order clears the cart and opens a sample order.
