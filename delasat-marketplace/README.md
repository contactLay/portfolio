# Delasat marketplace

Multi-vendor marketplace for local food and handmade goods from Moldovan villages. Each producer runs a shop and ships their own parcels.

**Status:** in launch. Public preview: https://delasat.com

## What it is

A marketplace where small producers (cheese, honey, wine, bread, crafts) sell directly to buyers across Moldova. One cart can hold products from several producers; at checkout the order is split per producer and each producer ships their own parcel through Nova Post.

## The problem

Village producers rarely have a website, card acquiring or a courier contract. They need a shop they can run from a phone, payouts by bank transfer (Stripe Connect is not available in Moldova) and delivery that works from any village. The platform has to keep each producer's data and orders apart and protect admin and seller accounts.

## My role

Built the platform on top of the open-source Mercur multi-vendor framework (Medusa v2): custom modules, producer onboarding and KYC, security hardening, Nova Post fulfilment, payment integration, Romanian and Russian localisation, deployment and end-to-end testing.

## Stack

TypeScript, Node.js, Medusa v2, Mercur 2.4, Next.js 16 and React 19 (storefront), React admin and vendor panels, PostgreSQL 16, Redis, Meilisearch, Docker Compose, Caddy, Turborepo, Vitest, Playwright, WireMock.

## Key features

- **Producer onboarding with KYC**: document upload, an admin approval queue with step-up authentication, and verified status before a producer can sell.
- **Two-factor authentication (TOTP)** enforced for admins and producer accounts, with a two-step login and an enrolment page.
- **Multi-producer cart**: one checkout, stored as an order group with one order per producer.
- **Nova Post fulfilment in the producer panel**: pickup points and courier delivery at checkout, a parcels page to accept, prepare, label and ship orders, and a scheduled tracking job. Cash on delivery supported.
- **Card and instant QR payments** through the bank's hosted checkout (maib Checkout API v2): integrated, waiting for merchant keys.
- **Security-first base**: built on Mercur 2.4.1 rather than 2.3.7, which is affected by two published security advisories, including a critical cross-seller access issue.
- **Tested before launch**: courier and bank APIs mocked with WireMock for automated tests, and a full A to Z run on the deployed site (shopper checkout with two producers, producer onboarding, KYC approval, product approval, parcel shipped, admin cancel).

## Architecture

```mermaid
flowchart LR
  B[Shopper] --> GW[Caddy HTTPS]
  P[Producer] --> GW
  A[Admin] --> GW
  GW --> SF[Next.js storefront]
  GW --> VP[Vendor panel]
  GW --> AP[Admin panel]
  SF --> API[Medusa v2 + Mercur API<br/>custom modules]
  VP --> API
  AP --> API
  API --> PG[(PostgreSQL)]
  API --> RD[(Redis)]
  API --> MS[(Meilisearch)]
  API -->|points, labels, tracking| NP[Nova Post API]
  API -->|hosted checkout| BK[Bank payment API]
  BK -->|callback| API
```

## Screenshots

Storefront home (desktop and mobile):

![Storefront home, desktop](screenshots/home-desktop.png)

<img src="screenshots/home-mobile.png" alt="Storefront home, mobile" width="300">

---

Source code is private (client project). Happy to walk through it on a call.
