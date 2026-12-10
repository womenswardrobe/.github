<div align="center">

# WOMEN'S WARDROBE

### A boutique online store, built from scratch

A full-stack, mobile-first online store for women's clothing, made for the Ukrainian market —
**Nova Poshta** delivery, **WayForPay** payments, and an admin panel that fills the catalogue
almost by itself.

[![Live](https://img.shields.io/badge/live-womenswardrobe.store-000000?style=for-the-badge)](https://womenswardrobe.store)
&nbsp;
![Status](https://img.shields.io/badge/status-in%20production-000000?style=for-the-badge)
&nbsp;
![Source](https://img.shields.io/badge/source-proprietary-8a8a8a?style=for-the-badge)

<br/>

![Next.js](https://img.shields.io/badge/Next.js%2015-000?logo=next.js&logoColor=fff)
![React](https://img.shields.io/badge/React%2019-20232a?logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=fff)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20v4-38bdf8?logo=tailwindcss&logoColor=fff)
![Express](https://img.shields.io/badge/Express-000?logo=express&logoColor=fff)
![Prisma](https://img.shields.io/badge/Prisma-2d3748?logo=prisma&logoColor=fff)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?logo=postgresql&logoColor=fff)

</div>

---

> **Note** — The code of this organisation is **proprietary / closed source**. This page is a
> public overview of the product and the engineering behind it. The store is live in
> production, serving real customers and orders.

---

## ✨ What it is

**WOMEN'S WARDROBE** is a custom-built online store for women's clothing — no Shopify or
WooCommerce underneath. It is **mobile-first**, in **Ukrainian 🇺🇦 with an English version**,
and made for shoppers who arrive from Instagram and buy from their phones: a calm
black-and-white boutique look, fast pages, and a checkout that takes a minute.

<div align="center">

| 🛍️ Shopping | 🚚 Delivery | 💳 Payments |
|:---:|:---:|:---:|
| Editorial, fast, SEO-tuned | Nova Poshta across Ukraine | Card, Apple/Google Pay, cash on delivery |

</div>

---

## 🛍️ Storefront features

- **Boutique, mobile-first design** — its own visual language, not a template.
- **Rich product pages** — colour and size variants with their own prices and stock, size
  charts, materials, delivery estimates, swipeable galleries with zoom.
- **"Cheaper together" add-ons** — a ribbon of matching items at a special price; a pop-up
  lets the shopper pick the colour and size without leaving the page.
- **Cart, favourites and checkout** with live Nova Poshta city and branch search.
- **Flexible payments** — card and Apple/Google Pay via WayForPay, or cash on delivery.
- **Promo codes** with protection against code guessing.
- **Customer reviews**, order status pages, and a live "added to cart" flow tuned for phones.
- **SEO built in** — server rendering, structured data, sitemap, social cards, and
  self-hosted fonts and optimised images for good Core Web Vitals.

## 🧑‍💼 Admin panel

- **Catalogue, orders, customers, reviews, promo codes, analytics** in one place, with
  staff roles and per-section permissions.
- **Product assistant** — paste a link to an Instagram or Telegram post and it drafts the
  product card: photos, name, description, colours and sizes, ready for a human to check.
- **Curated navigation, policies and theme** editable without a developer.
- **Instant Telegram notifications** about new orders for the team.

## 🚚 Operations & integrations

- **Nova Poshta API** — city and branch lookup, waybill tracking.
- **WayForPay** — hosted card payments with callback reconciliation.
- **Telegram** — order notifications to staff.
- **Cloudflare** — TLS edge, caching and bot protection (Turnstile).

---

## 🧩 Engineering highlights

- **🧪 Test stand before production** — every change is deployed to a private copy of the
  shop with real catalogue data first, and released only after it has been checked there.
- **⚡ Builds off the production server** — the storefront is compiled on a build machine and
  the finished build is swapped in, so the shop never slows down during a release.
- **🖼️ On-the-fly image optimisation** — originals are kept untouched; light variants are
  generated with **sharp** and served responsively.
- **🔐 Security by default** — Argon2 password hashing, two-factor login for staff, captcha,
  rate limiting, automatic lock-out of addresses that guess passwords, and an admin area
  that is invisible to anyone who is not signed in.
- **🧱 Clean separation** — a framework-free domain and data **core** that the HTTP **API**
  consumes, keeping business logic out of the transport layer.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U["📱 Shopper"] -->|HTTPS| E["Cloudflare + nginx · TLS edge"]
    E -->|"/*"| W["Next.js 15 · App Router<br/>Storefront + admin"]
    E -->|"/api/*"| A["Express + TypeScript<br/>REST API"]
    W -->|SSR data| A
    A --> C["@ww/core · domain & data layer"]
    C --> DB[("PostgreSQL<br/>via Prisma")]
    A -.-> NP["Nova Poshta API"]
    A -.-> PAY["WayForPay"]
    A -.-> TG["Telegram"]
    A -.-> AI["Product assistant"]
```

<div align="center">

**Frontend** renders the storefront and admin · **API** owns catalogue, checkout and
integrations · **Core** holds framework-free business logic · **Postgres** is the single
source of truth.

</div>

---

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Zustand |
| **Backend** | Node.js, Express, TypeScript, Zod |
| **Data** | PostgreSQL, Prisma ORM |
| **Media** | sharp (image variants, generated cards) |
| **Auth & security** | Argon2, TOTP 2FA, JWT, Helmet, rate limiting, Cloudflare Turnstile |
| **Integrations** | Nova Poshta, WayForPay, Telegram |
| **Infra** | VPS · nginx · Cloudflare · systemd |

---

<div align="center">

**[🌐 womenswardrobe.store](https://womenswardrobe.store)**

Designed and built as a complete, production-grade commerce platform.
<br/>
<sub>© WOMEN'S WARDROBE — all rights reserved. Code is proprietary; this page is provided for reference.</sub>

</div>
