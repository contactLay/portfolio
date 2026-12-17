# LayTech: B2B industrial equipment marketplace

**Live:** https://laytech.ai

A procurement platform where buyers post multi-line requests for quotation, suppliers quote per line, and buyers compare offers and split awards with a weighted scoring model. AI agents assist each step.

## What it is

A B2B marketplace for industrial and warehouse equipment. A buyer describes a project (for example racking plus reach trucks for a new warehouse), suppliers quote line by line, and the buyer awards each line to the best offer. Around that flow: supplier verification, an admin console for staff, a data room and AI assistants.

## The problem

Equipment procurement is a multi-supplier, multi-line process that usually lives in e-mail and spreadsheets. The platform holds commercial data for many companies, so access control and traceability matter as much as the buying flow itself.

## My role

Lead developer: architecture, database and security model, procurement engine, AI agent layer, admin console and deployment.

## Stack

Next.js 15 (App Router), React, TypeScript, Tailwind CSS, Supabase (PostgreSQL, Auth, Storage), Refine and Ant Design (admin console), next-intl, Vitest, Docker. LLM providers: Google Gemini, Groq, xAI Grok, Anthropic Claude.

## Key features

- **Roles and permissions**: buyers, sellers and staff roles (admin, finance, compliance, verification, analytics, moderator, support), each with its own permission bundle, checked in every server route before any data access.
- **PostgreSQL row-level security** on every table as the second layer: owner-only policies for user data, admin tables closed to anonymous and regular users, and personal data on profiles readable only by its owner. Policy changes were rehearsed in a disposable Postgres clone with transaction-rollback test suites.
- **Tamper-proof audit log**: rows cannot be updated or deleted, only the server can write them, and every console create, update, delete and moderation action is recorded.
- **Procurement engine**: multi-line RFQs, per-line quotes, MEAT scoring (pass/fail gates, min-max normalisation, weights, ranking), total cost of ownership, abnormally-low-bid flags and split awards across suppliers. Unit-tested.
- **AI agents with tool calling**: a model-agnostic dispatcher tries providers in order (Gemini, then Groq, then Grok; the higher tiers start with Claude), so a quota limit or outage at one provider is invisible to the user. A bounded tool loop, with every run and tool call stored for review, per-user daily caps and per-IP limits for anonymous use.
- **Agents in the workflow**: RFQ intake from a chat, an award advisor grounded in the deterministic scoring engine, supplier quote drafting, RFQ lines extracted from an uploaded PDF or photo, and lead triage. Write actions such as finalising an award go to a human approval inbox instead of executing.
- **Admin console** (Refine): 28 sections with per-role menus, a Cmd-K palette, charts with drill-down, and natural-language questions answered from live statistics.
- **Data room**: grants per person down to section, subfolder or single file, short-lived signed download links, server-side previews of PDF, Word and Excel files, and fuzz tests over random folder trees showing that grant changes never leak access across sections.

## Architecture

```mermaid
flowchart LR
  U[Buyers and suppliers] --> APP[Next.js app<br/>server components + route handlers]
  S[Staff] --> CON[Admin console<br/>Refine + Ant Design]
  CON --> API[Console API<br/>role and permission check]
  APP --> AG[Agent runtime<br/>tool loop + approvals]
  APP --> DB[(Supabase Postgres<br/>RLS on every table)]
  API --> DB
  AG -->|tools wrap gated actions| DB
  AG --> LLM{Provider chain}
  LLM --> P1[Claude]
  LLM --> P2[Gemini]
  LLM --> P3[Groq]
  LLM --> P4[Grok]
  DB --> AL[(Append-only audit log)]
  APP --> FS[(Private storage<br/>signed URLs)]
```

---

The product is not public yet, so there is no link or screenshot here. Source code is private. Happy to walk through it on a call.

## Inside the product
Signed-in screens with personal and customer data replaced by neutral placeholders.

**Console dashboard**

![Console dashboard](screenshots/inside/01-console-dashboard.png)

**Console insights**

![Console insights](screenshots/inside/02-console-insights.png)

**Roles permissions matrix**

![Roles permissions matrix](screenshots/inside/03-roles-permissions-matrix.png)

**Console rfq pipeline board**

![Console rfq pipeline board](screenshots/inside/04-console-rfq-pipeline-board.png)

**Console payouts board**

![Console payouts board](screenshots/inside/05-console-payouts-board.png)

**Console compliance triage**

![Console compliance triage](screenshots/inside/06-console-compliance-triage.png)

**Console ai ask and rag**

![Console ai ask and rag](screenshots/inside/07-console-ai-ask-and-rag.png)

**Buyer rfq portfolio**

![Buyer rfq portfolio](screenshots/inside/08-buyer-rfq-portfolio.png)

**Buyer rfq detail line items**

![Buyer rfq detail line items](screenshots/inside/09-buyer-rfq-detail-line-items.png)

**Buyer quote comparison**

![Buyer quote comparison](screenshots/inside/10-buyer-quote-comparison.png)

**Compare award meat scoring**

![Compare award meat scoring](screenshots/inside/11-compare-award-meat-scoring.png)

**Compare award line bids**

![Compare award line bids](screenshots/inside/12-compare-award-line-bids.png)

**Rfq builder project types**

![Rfq builder project types](screenshots/inside/13-rfq-builder-project-types.png)

**Rfq builder 5 step wizard**

![Rfq builder 5 step wizard](screenshots/inside/14-rfq-builder-5-step-wizard.png)

**Buyer workspace ask laytech assistant**

![Buyer workspace ask laytech assistant](screenshots/inside/15-buyer-workspace-ask-laytech-assistant.png)
