# Development Guide

> How to set up, run, test, and contribute to Nords.

---

*This page is a placeholder — full setup instructions coming soon.*

## Quick Start

```bash
# Install dependencies (pnpm workspaces)
pnpm install

# Start dev servers
pnpm dev

# Build client
pnpm --filter client build

# Run client tests
pnpm --filter client test run
```

## Prerequisites

- Node.js 20+
- pnpm 9+
- PostgreSQL 15+
- Firebase project (for auth)

## Environment Variables

Copy `.env.example` to `.env` and fill in:

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `VITE_FIREBASE_*` | Firebase config for client auth |
| `VITE_API_URL` | Backend URL (default: `http://localhost:3000`) |
| `VITE_SKIP_AUTH` | Set `true` to bypass auth in local dev |

---

*More detail coming — check back soon.*
