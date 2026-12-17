# Courier integrations (Nova Post)

Shipping integrations with the Nova Post API for Moldovan e-shops: a pickup-point picker at checkout, automatic waybills tied to the accounting system, cash on delivery and tracking. Plus a landing page for business pickup and a Telegram app for courier office staff.

**Live:** https://novapost.info and https://macksprofessional.md

## What it is

Three pieces of work around one courier:

1. **Macks Professional e-shop** (professional nail and beauty supplies): Nova Post delivery added to an existing Laravel shop whose orders, stock and invoices are run from 1C accounting.
2. **novapost.info**: a landing page for businesses in Chisinau that want free parcel pickup from their office, with a tariff calculator and an office map, in four languages.
3. **Staff app**: a Telegram Mini App and bot for the team of a courier franchise office: shifts, check-in and parcel scanning.

The Laravel module is documented class by class in [laravel-courier-module](../laravel-courier-module/). The same courier API also runs on the [Doina Vin shop](../doinavin-shop/).

## The problem

Before the integration, Macks staff retyped each delivery address into 1C and created waybills one by one in the courier's web portal. The goal: customers choose an office, parcel locker or courier at checkout; a waybill is created automatically once the sale is posted in 1C; cash orders carry the cash-on-delivery amount; and no parcel is ever created twice, even when the courier API times out.

## My role

Integration developer: design, code, deployment and support of the Nova Post module on the client's live shop, the 1C add-on for the office picker, the landing page and the staff app.

## Stack

- **Shop integration:** PHP 7.4, Laravel 7, Nova Post API, 1C:Enterprise (HTTP feed and BSL form code), Leaflet and OpenStreetMap, cron.
- **Landing page:** static HTML, CSS and JavaScript, MapLibre, nginx.
- **Staff app:** React, Vite, TypeScript, Express, Telegram Bot API and Mini Apps, Google Sheets API, ZXing barcode scanning, Docker.

## Key features

- **Checkout picker** for Nova Post offices, parcel lockers and courier, with search and a map. Points and localities are refreshed daily from the public API, and locality names typed in Romanian or Cyrillic spelling are matched.
- **Automatic waybills gated on accounting**: a waybill is created only for a posted 1C sales document; weight, total and the cash-on-delivery amount come from that document, and address or recipient corrections made in 1C are written back to the site.
- **Heavy orders**: orders above the 30 kg parcel limit are split into equal parcels on one waybill.
- **Self-healing error queue**: after a timeout the module looks up the shipment the courier may already have created and adopts it instead of creating a duplicate; timeouts are retried automatically.
- **Staff screens** for waybill errors, orders waiting for their accounting document and quick order search; tracking updates run on a schedule.
- **1C add-on**: an office and parcel-locker picker inside the 1C order form, nearest points first, with a live availability check for the chosen point.
- **Safe releases on FTP-only hosting**: a drift check against the live files before every upload and a one-command rollback.
- **Staff app**: Telegram initData signature checks with role-based access, a shift schedule, one-tap check-in and check-out, leave requests with manager approval, and parcel-list checklists scanned with the phone camera.

## Architecture

```mermaid
flowchart LR
  C[Customer] --> CO[Shop checkout<br/>Nova Post picker]
  CO --> SDB[(Shop database)]
  SDB -->|order import| ONE[1C accounting]
  ONE -->|posted sales documents| AW[Waybill module<br/>scheduled runs]
  AW -->|create, adopt, cancel| NP[Nova Post API]
  NP -->|statuses| AW
  AW -->|waybill, corrections| SDB
  ST[Shop staff] --> ADM[Staff screens<br/>errors, waiting, search]
  ADM --> SDB
  OP[Office staff] --> TMA[Telegram Mini App + bot]
  TMA --> GS[(Google Sheets)]
```

## Screenshots

novapost.info (desktop and mobile):

![novapost.info, desktop](screenshots/novapost-info-desktop.png)

<img src="screenshots/novapost-info-mobile.png" alt="novapost.info, mobile" width="300">

Macks Professional shop (the Nova Post integration sits in its checkout and staff screens):

![Macks Professional home page](screenshots/macks-home-desktop.png)

---

Source code is private (client projects). Happy to walk through it on a call.
