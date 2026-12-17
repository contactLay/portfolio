# Doina Vin wine e-shop

Online shop, cellar visits and events for a family winery in Moldova, built on WordPress and WooCommerce with a custom layer of plugins.

**Live:** https://doinavin.md

## What it is

The winery's main website: wine catalogue, shop, cellar visits and events, in Romanian, Russian and English. Customers pay by card or cash, receive their wine through Nova Post anywhere in Moldova (office, parcel locker or courier) and can track the order on the site.

## The problem

The winery needed one site that sells wine simply and within the rules: card payments through a Moldovan bank, delivery to lockers and offices, an age check for alcohol, and reasons for customers to come back. The earlier setup stacked third-party plugins and theme skins that slowed the site down and fought each other's styles.

## My role

Design and development of the custom layer (theme and must-use plugins), the payment and courier integrations, hosting, backups, deployment and operations.

## Stack

WordPress, WooCommerce, PHP 8.2, MariaDB, Redis object cache, nginx, Docker Compose, Cloudflare Tunnel, restic backups, maib e-Commerce Checkout API, Nova Post API. AI assistant prototype: Python and the Claude API.

## Key features

- **Card payments** through the bank's hosted checkout (maib e-Commerce), with the bank callback moving the order to "processing". Running on production keys.
- **Nova Post delivery** to offices, parcel lockers and the door: courier price from the real Nova Post tariff, locker size check, delivery estimate, waybill creation from the order screen, return waybills, a handover list for pickups, and tracking through webhooks plus an hourly poll.
- **Order tracking page**: customers find an order by number and phone or e-mail, or by the Nova Post waybill number alone.
- **Rewards programme**: points per completed order, review points, invite-a-friend, a tasting passport across the winery's ranges, a wine quiz, levels, daily check-in and missions. No chance-based mechanics, in line with Moldovan rules on alcohol promotion.
- **Offers engine**: welcome coupon, flash deals that refuse a wine discounted in the previous 30 days, cart-value thresholds and bottle-quantity discounts.
- **Checkout details**: one-click order that works without JavaScript, mandatory 18+ confirmation, GDPR cookie consent with Google Analytics loaded only after consent.
- **House plugins instead of a plugin pile**: own RO/RU/EN language layer, a site chat answered by the team from Telegram, automatic PDF tech sheets per wine, and a page cache that answers before WordPress loads.
- **AI shop assistant (prototype)**: a chat that reads the live catalogue through the WooCommerce Store API, recommends in-stock wines as product cards and hands leads to the team. Claude with prompt caching.

## Architecture

```mermaid
flowchart LR
  C[Customer browser] --> CF[Cloudflare edge]
  CF --> T[Tunnel]
  T --> N[nginx + page cache]
  N --> WP[WordPress + WooCommerce<br/>custom theme + mu-plugins]
  WP --> DB[(MariaDB)]
  WP --> R[(Redis object cache)]
  WP -->|payment session| M[Bank hosted checkout]
  M -->|callback| WP
  WP -->|tariffs, waybills| NP[Nova Post API]
  NP -->|status webhooks| WP
  WP <-->|site chat relay| TG[Telegram bot]
  BK[Nightly encrypted backups] -.-> DB
  AI[AI assistant prototype<br/>Python + Claude] -.->|Store API| WP
```

## Screenshots

Home page (desktop and mobile):

![Home page, desktop](screenshots/home-desktop.png)

<img src="screenshots/home-mobile.png" alt="Home page, mobile" width="300">

Rewards programme rules:

![Rewards rules](screenshots/rewards-rules-desktop.png)

Order tracking (by order number or Nova Post waybill):

![Order tracking](screenshots/order-tracking-desktop.png)

---

Source code is private (client project). Happy to walk through it on a call.
