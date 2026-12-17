# Laravel courier module (Nova Post)

A Nova Post shipping module I designed and built inside the live Macks Professional e-shop (professional nail and beauty supplies), a Laravel 7 / PHP 7.4 site whose orders, stock and invoices are run from 1C accounting. **I built the module; the shop itself was built and is hosted by others.**

**Live:** https://macksprofessional.md

## What it does

- **Checkout:** customers choose a Nova Post office, parcel locker or courier, with a search over the points of their district and a map; the order stores the chosen point.
- **Waybills tied to 1C:** a waybill (AWB) is created automatically only once the sale is posted in 1C; weight, order total and the cash-on-delivery amount come from that document, and corrections made in 1C win over the site.
- **Cash on delivery:** the COD amount is set on the waybill from the accounting document; lockers are excluded for COD.
- **Tracking:** statuses come from an hourly poll, with webhook support built in; customer e-mails for shipped, arrived and storage-ending parcels are built in behind their own flag; a public tracking page looks up any waybill number.
- **Staff tools:** waybill errors with retry, orders waiting for their 1C document, bulk waybills, A4 label printing, the handover list and the courier's pickup registry, redirects and return waybills.

## The problem

Before the module, staff retyped each delivery address into 1C and created waybills one by one in the courier's web portal. The shop runs on shared cPanel hosting with FTP-only deploys, no build step and no staging besides a copy that talks to the live 1C, so the module had to be safe to switch on and off in production without touching the rest of the shop.

## My role

Design, code, deployment and support of the module: about 30 service classes (around 9,000 lines of PHP) plus controllers, a console command, plain-PHP view templates, front-end and admin JavaScript, SQL for its own tables and labels, and self-check scripts. Also a companion 1C add-on (BSL) that adds an office and locker picker inside the 1C order form.

## Stack

PHP 7.4, Laravel 7 (routing, controllers, Artisan console commands, query builder), MySQL, Guzzle 6, vanilla JavaScript (ES5, no build step) with jQuery, Leaflet and OpenStreetMap, Nova Post REST API, 1C:Enterprise HTTP service, cron.

## Architecture

The module lives in `app/Services/NovaPost/` and hooks into the existing shop at a few points (order creation, the admin order page, the orders list), each behind a feature flag.

| Layer | Classes | Responsibility |
| --- | --- | --- |
| Entry points | `OrderController` hooks, `Admin\NovaPostController`, `NovaPostWebhookController`, `NovaPostWebCronController`, `NovaPostCronCommand`, `NovaPostTrackController` | Checkout validation, staff actions, tracking webhooks, scheduled work, the public tracking page |
| API client | `NpClient` | The one client for the Nova Post API: auth, timeouts, TLS verification, no redirects, POST never retried |
| Domain logic | `NpCheckout`, `NpAwb`, `NpPayload`, `NpAuto`, `NpRealization`, `NpBulk`, `NpExtras` | Checkout row, waybill gate and creation, shipment payload, automatic waybills and error queue, the 1C document feed, bulk work, redirects and returns |
| Tracking | `NpTrack`, `NpStatus`, `NpWebhook`, `NpMail` | Status polling and webhooks, status mapping, customer e-mails |
| Reference data | `NpPoints` | Offices, lockers and localities from the public API, refreshed daily outside customer requests |
| Scheduler | `NpCron` | One run under a file lock: points refresh, tracking poll, 1C poll, automatic waybills, e-mails, staff alerts |
| Infrastructure | `NpFlags`, `NpSettings`, `NpShipments`, `NpLog` | Feature flags, key/value settings, the module's own shipments table, a log that never records phones, keys or query strings |
| Staff UI | `NpAdminV2`, `NpAdminView`, `NpOrdersList`, `NpView` | Admin list and order block, the orders-list column, front-end markup |

```mermaid
flowchart TB
  subgraph Shop[Existing Laravel 7 shop]
    OC[Checkout: OrderController]
    AC[Admin: NovaPostController]
  end
  CMD[Artisan novapost:cron] --> CR[NpCron<br/>file lock]
  WC[Web cron endpoint<br/>key + IP gated] --> CR
  WH[Webhook endpoint] --> TK[NpTrack]
  OC --> CK[NpCheckout]
  CK --> SH[(orders_novapost<br/>append-only history)]
  CR --> PT[NpPoints]
  CR --> RL[NpRealization]
  CR --> AU[NpAuto]
  CR --> TK
  CR --> ML[NpMail]
  RL -->|posted sales documents| ONE[1C HTTP service]
  AU --> AW[NpAwb]
  AC --> AW
  AW --> PL[NpPayload<br/>pure, no I/O]
  AW --> CL[NpClient]
  TK --> CL
  PT --> CL
  CL --> NP[Nova Post API]
  AW --> SH
  TK --> SH
```

## Engineering decisions

- **Feature flags with a kill switch:** every flag is read uncached from the environment and is on only for the exact value `1`; with a flag off, every hooked page renders byte-identical to the shop without the module, and a kill file turns the whole module off at once.
- **Never break the shop:** every public method catches its own errors and writes them to the module log; the shop's order tables are read, never written; 1C stays the owner of order status.
- **Pure core, tested bare:** the shipment payload builder and the status mapper use no facades, database, environment or network, so self-check scripts run them without Laravel.
- **No duplicate parcels:** POST requests to the courier are never retried; after a timeout the module looks up the shipment the courier may already have created (by order number) and adopts it instead of creating a second one.
- **Heavy orders:** above the 30 kg parcel limit the payload splits the order into equal parcels on one waybill.
- **Bounded work on shared hosting:** bulk waybills are sent in chunks so no request outlives the PHP time limit; the cron takes a file lock so the Artisan job and the web-cron fallback never overlap.

## Screenshots

The public parcel tracking page added by the module (desktop and mobile). The checkout picker is not shown because reaching it on the live shop needs a real cart and checkout, which query stock in the client's accounting system.

![Parcel tracking page, desktop](screenshots/tracking-page-desktop.png)

<img src="screenshots/tracking-page-mobile.png" alt="Parcel tracking page, mobile" width="300">

---

Source code is private (client project). Happy to walk through it on a call.
