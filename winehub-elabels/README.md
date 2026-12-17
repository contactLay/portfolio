# WineHub e-labels

EU wine e-labels for Moldovan wineries: one QR code per wine, or per lot, that opens the ingredients and nutrition label in the reader's language.

**Live demo:** https://winehub.md (a demo preview of the marketplace: nothing is sold or shipped). Example label: https://winehub.md/e/1502

## What it is

A module of WineHub, a multi-winery marketplace demo built on WordPress, WooCommerce and Dokan. Wineries fill in a label once in their panel, publish it and print a QR code whose address never changes. The public page shows ingredients, allergens, energy and nutrition values in five languages.

The marketplace around it lets one cart hold wines from several wineries and splits the order into one parcel per winery, with Nova Post pickup points at checkout and a Romanian, Russian and English interface.

## The problem

EU labelling rules let wineries move the ingredient list and nutrition table behind a QR code, on a page that carries no sales content and does not track the reader. Small wineries need that page to be free, permanent, correct in the buyer's language and quick to fill in, without paying for a separate SaaS per wine.

## My role

Designed and built the module end to end: data model, winery editor, public label renderer, static publishing and the web server rules.

## Stack

WordPress, WooCommerce, Dokan (multi-vendor), PHP must-use plugins, Caddy, Docker, Cloudflare.

## Key features

- **GS1 Digital Link style addresses**: `/01/<GTIN>` and `/01/<GTIN>/10/<lot>`, plus `/e/<id>` for wines without a barcode yet. GTIN check digits are validated and a GTIN cannot be claimed by two wineries.
- **Five label languages** (Romanian, English, Russian, German, Polish) from one dictionary of EU nutrition terms, ingredient categories and additive codes. The language comes from the browser or a switcher; units and country names follow the reader's language.
- **Energy value** calculated with the EU conversion factors from alcohol and sugar, unless the winery declares it.
- **Editor inside the WooCommerce product**: per-language text grid, autosave, copy from another wine, per-lot QR codes, draft preview, SVG QR download, a 5-step wizard and a printable back-label kit.
- **Immutable published versions**: each publish writes a versioned record with a content hash, the author and the time.
- **Static, private label pages**: published labels are written to static HTML and served by the web server before WordPress is reached. No scripts, no cookies, a strict Content-Security-Policy, and visitor IP addresses are not logged.
- **Multi-tenant access**: each winery sees and edits only its own wines; platform admins see all of them with a winery filter.

## Architecture

```mermaid
flowchart LR
  W[Winery staff] -->|edit, publish| WP[WordPress + WooCommerce<br/>e-label module]
  WP -->|versioned record| V[(Label versions)]
  WP -->|render on publish| S[Static HTML<br/>per wine, lot, language]
  Q[Shopper scans QR] --> E[Cloudflare edge]
  E --> CD[Caddy]
  CD -->|published label| S
  CD -->|preview or unknown address| WP
```

## Screenshots

Public e-label (desktop and mobile):

![E-label, desktop](screenshots/elabel-desktop.png)

<img src="screenshots/elabel-mobile.png" alt="E-label, mobile" width="300">

The e-label service page on the marketplace demo:

![E-label service page](screenshots/elabel-service-desktop.png)

---

Source code is private. Happy to walk through it on a call.

## Inside the admin
Signed-in screens with personal and customer data replaced by neutral placeholders.

**Elabel wines dashboard**

![Elabel wines dashboard](screenshots/inside/01-elabel-wines-dashboard.png)

**Elabel 5 step wizard**

![Elabel 5 step wizard](screenshots/inside/02-elabel-5-step-wizard.png)
