# Home network and heating Telegram bots

Two Telegram bots that run a family home: one for the network, one for heating and ventilation. Built for daily use by the whole family, on a phone, with one card on screen at a time.

## What it is

- **Network bot:** who is home, per-person and per-device usage for the day and the week, hourly charts, and pausing or allowing devices. Data comes from the router's own counters every 60 seconds, so no app is needed on any device.
- **Heating bot:** readings from the home's heat-recovery ventilation unit through its local read-only API, an overview that compares today with yesterday at the same time, and graphs on request.

## My role

Everything: design, code, deployment and day-to-day iteration based on family feedback.

## Stack

Python, Telegram Bot API, MikroTik RouterOS API, the ventilation unit's local JSON API, image cards rendered server-side, Docker, git with tests run inside each new image before it replaces the running one.

## Key features

- One card per screen: a new card replaces the old one, so the chat stays clean
- Bottom bar with three keys (Network, Heating, More) and short panels with 2-3 buttons
- Usage rings and hour-by-hour strips per person and per shared device (TV, printer, robot vacuum)
- Add a device by typing its MAC or IP; the bot resolves it from the router and the Wi-Fi system
- Read-only access to the ventilation unit: control endpoints are never called
- Deploys are versioned: build, test inside the new image with networking off, then swap, keeping the previous image for rollback

## Architecture

```mermaid
flowchart LR
  U[Family members on Telegram] --> B[Bots in Docker]
  B --> R[Router counters every 60 s]
  B --> V[Ventilation unit local API, read-only]
  B --> S[(State and daily usage)]
  B --> C[Rendered image cards]
  C --> U
```
