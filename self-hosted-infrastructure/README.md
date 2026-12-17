# Self-hosted infrastructure

Docker hosts on Azure and Google Cloud behind Cloudflare that run the web shops, marketplaces, APIs, workflow automation and mail for several small companies.

## What it is

The production hosting behind most of the projects in this repository: WordPress shops, a Next.js app with self-hosted Supabase, a Medusa marketplace, a RAG service, Telegram bots, n8n workflow automation, and self-hosted mail for several domains.

## The problem

Small companies on a tight budget need production hosting, mail and backups without per-seat SaaS bills, but with the same guarantees: TLS everywhere, no open admin ports, backups that have been restored for real, mail that reaches the inbox, and an alert when something breaks.

## My role

Sole administrator: design, migrations, hardening, backups, monitoring and incident recovery.

## Stack

Ubuntu, Docker and Docker Compose, Azure VMs (managed disks, Azure Backup, network security groups), Google Cloud Compute Engine, Cloudflare (DNS, Tunnels, DNSSEC), Caddy, nginx, Stalwart mail server, Postfix, an authenticated SMTP relay, Let's Encrypt (certbot DNS-01), restic with S3-compatible object storage, WireGuard, fail2ban, n8n, cron, ntfy.

## Key features

- **No public web ports:** every website and API is published through Cloudflare Tunnels to services bound to localhost; Caddy and nginx route inside the host; SSH is limited to known source addresses.
- **Self-hosted mail for several domains** on Stalwart, each mail tenant with its own public IP and reverse DNS so the companies do not look linked; SPF, DKIM (RSA and Ed25519), DMARC, TLS-RPT, CAA and DNSSEC; outbound mail goes through an authenticated relay because the clouds block port 25.
- **Mail migration off shared hosting:** 19 mailboxes (about 21 GB) copied with imapsync and the original password hashes imported, so no user had to change a password or a client setting.
- **Hybrid and upgraded mail:** for one domain, Google Workspace stays the MX and forwards unknown recipients to the self-hosted server; that server was upgraded from 0.10 to 0.16, and when one in-place migration corrupted accounts it was rolled back from disk snapshots and rebuilt clean with the mail re-imported.
- **Layered backups:** daily Azure VM backup with 30-day retention, disk snapshots before risky changes, and nightly encrypted restic backups to object storage. A full mail-store restore from the daily backup has been done for real, in about 15 minutes.
- **Certificates on autopilot:** DNS-01 renewal through the Cloudflare API, with deploy hooks that push each new certificate into the mail server; a forced test renewal caught a silent re-injection bug two months before it would have caused an outage.
- **Alerts only on problems:** disk, container health, certificate expiry, mail queue, failed logins, DNS blocklists and account count, sent to a phone push channel; guard wrappers refuse destructive mail-admin commands unless explicitly overridden.

## Architecture

```mermaid
flowchart LR
  U[Visitors and staff] --> CF[Cloudflare<br/>DNS, DNSSEC, tunnels]
  CF -->|tunnel| AZ[Azure Docker host]
  CF -->|tunnel| GC[Google Cloud Docker host]
  AZ --> RP[Caddy and nginx]
  RP --> APPS[Shops, marketplaces, APIs,<br/>self-hosted Supabase, bots]
  GC --> N8N[n8n workflows]
  IN[Inbound mail] --> MS[Stalwart mail servers<br/>own IP and PTR per tenant]
  MS -->|outbound| RL[Authenticated SMTP relay]
  AZ --> BK[Daily VM backup<br/>+ disk snapshots]
  APPS -->|nightly restic| OS[(Object storage)]
  MON[Monitoring cron] -->|alerts| PH[Phone push]
```

---

Configuration is private. Happy to walk through it on a call.
