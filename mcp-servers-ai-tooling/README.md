# MCP servers and AI tooling

Model Context Protocol (MCP) servers, and the setup around them, that give an AI assistant controlled access to documents, chats, databases and a long-term memory store.

## What it is

The working environment I use for AI-assisted development and operations: one custom-built MCP server, open-source servers that I fixed and hardened, a self-hosted memory service split by company, and the plumbing that keeps all of them registered, scoped and within the machine's resources.

## The problem

An assistant is only as useful as what it can reach, but every connection is also a risk: credentials, writes to the wrong account or company, runaway processes. In practice, servers defined in several config files disappeared silently after tool updates, and every parallel session started its own copy of every local server until the machine ran out of memory.

## My role

Built the Google Drive server and the memory hooks, patched the WhatsApp bridge, and designed the registration, on-demand and guard setup.

## Stack

Python (FastMCP), Go, Telethon, whatsmeow, Google Drive API, OAuth 2.0, Windows DPAPI, mem0, Claude Code hooks, MCP over stdio and HTTP.

## Key features

- **Custom Google Drive server across five Google accounts** (personal and Workspace): 13 tools for listing media and folders, real MD5 hashes, cross-account duplicate detection and a reversible trash workflow that always keeps one copy of each file.
- **Hardened auth:** tokens encrypted at rest with Windows DPAPI, atomic token writes and per-account locks, a per-account re-auth flag so one expired account never stops the others, retry with backoff on rate limits, and Drive-only scopes.
- **WhatsApp bridge fixes (Go, whatsmeow):** correct MIME types and file names for sent documents; a library update after a forced client-version change, with a switch to pure-Go SQLite so no C compiler is needed; and a media download fix that keeps the auth token in the media URL.
- **Telegram server (Telethon)** running as a full user account for reading and sending messages; I traced an orphaned-process leak in its launch chain that was eating memory.
- **Per-company memory over MCP:** a self-hosted memory service with one silo per company, each behind its own bearer token. A session-end hook summarises each session with an LLM and files the notes into the right silo; a pre-tool hook flags writes aimed at the wrong silo.
- **One map, self-healing registration:** all local servers in one folder with a map of where each one is registered; a session-start guard re-adds any always-on server that a tool update removed.
- **On-demand local servers:** browser automation, databases (Postgres, Supabase), messaging and document servers are off by default and switched on per project, after parallel sessions with their own copies nearly exhausted the machine's memory. Remote HTTP servers stay always on.

## Architecture

```mermaid
flowchart LR
  AI[AI assistant] --> SW[Session-start guard<br/>+ on-demand switch]
  SW --> GD[Google Drive server<br/>five accounts]
  SW --> TG[Telegram server]
  SW --> WA[WhatsApp server]
  WA --> BR[Go bridge]
  SW --> DB[Postgres and Supabase servers]
  GD --> GAPI[Google Drive API]
  AI -->|HTTP, bearer token per silo| MEM[(Memory service<br/>one silo per company)]
  HK[Session-end hook] -->|LLM summary per project| MEM
```

---

Source code is private. Happy to walk through it on a call.
