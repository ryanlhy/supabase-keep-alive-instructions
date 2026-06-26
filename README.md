# Supabase Keep-Alive Setup Guide

> **For AI agents**: Follow each step in order. All code blocks are complete and copy-paste ready. No external references are needed.

## Why this exists

Supabase **Free-tier** projects are automatically paused after approximately 1 week of inactivity. Once paused, the database is unreachable until you manually resume it in the Supabase dashboard.

This guide sets up a lightweight HTTP endpoint in your Next.js app that executes `SELECT 1` against the database to generate activity. A scheduler (Vercel Cron, n8n, or any HTTP cron service) hits this endpoint every few days to prevent the pause.

---

## Prerequisites

- Next.js project using the **App Router** (`app/` directory)
- **Prisma** installed with `@prisma/client` and a working `DATABASE_URL`
- `DATABASE_URL` pointing at your Supabase Postgres instance (found in Supabase Dashboard → Project Settings → Database → Connection string → URI)

---

## Step 1 — Create the Prisma singleton (skip if already exists)

If your project does not yet have a shared Prisma client, create `lib/prisma.ts`:

```ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
  });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

---

## Step 2 — Create the keep-alive API route

Create the file `app/api/cron/supabase-keepalive/route.ts` with the following content exactly:

```ts
import { NextRequest, NextResponse } from "next/server";

import { prisma } from "@/lib/prisma";

function getBearerToken(authorizationHeader: string | null): string | null {
  if (!authorizationHeader) return null;
  const [scheme, token] = authorizationHeader.split(/\s+/, 2);
  if (scheme?.toLowerCase() !== "bearer" || !token) return null;
  return token;
}

function getProvidedSecret(request: NextRequest): string | null {
  const bearer = getBearerToken(request.headers.get("Authorization"));
  if (bearer) return bearer;

  const custom = request.headers.get("x-cron-secret");
  if (custom) return custom;

  return null;
}

async function handleKeepAlive(request: NextRequest) {
  const expectedSecret = process.env.KEEPALIVE_CRON_SECRET;
  if (!expectedSecret) {
    return NextResponse.json(
      { error: "keepalive_not_configured" },
      { status: 503 },
    );
  }

  const provided = getProvidedSecret(request);
  if (!provided || provided !== expectedSecret) {
    return NextResponse.json({ error: "unauthorized" }, { status: 401 });
  }

  try {
    // Lightweight query to generate activity for Supabase free-tier projects.
    await prisma.$queryRaw`SELECT 1`;
    return NextResponse.json({ ok: true }, { status: 200 });
  } catch (error) {
    console.error("Supabase keep-alive query failed:", error);
    return NextResponse.json({ error: "database_unreachable" }, { status: 500 });
  }
}

export async function GET(request: NextRequest) {
  return handleKeepAlive(request);
}

export async function POST(request: NextRequest) {
  return handleKeepAlive(request);
}
```

---

## Step 3 — Add the environment variable

Generate a secure secret:

```bash
openssl rand -hex 32
```

Add the output value to your environment:

**`.env.local`** (development):
```env
KEEPALIVE_CRON_SECRET=<paste-generated-value-here>
```

**Production hosting platform** (e.g. Vercel → Project Settings → Environment Variables):
```
KEEPALIVE_CRON_SECRET=<same-value>
```

> If `KEEPALIVE_CRON_SECRET` is missing or empty, the endpoint returns **503** and does nothing — it is safe to deploy without it, but scheduling will not work until the variable is set.

---

## Step 4 — Schedule the keep-alive call

Pick one of the options below. Hitting the endpoint every **3 days** is sufficient to stay within Supabase's ~7-day inactivity window.

### Option A — Vercel Cron (recommended for Vercel-hosted apps)

Create `vercel.json` in the project root (or add the `crons` key if the file already exists):

```json
{
  "crons": [
    {
      "path": "/api/cron/supabase-keepalive",
      "schedule": "0 9 */3 * *"
    }
  ]
}
```

Vercel automatically sends a `Bearer` token matching the `CRON_SECRET` environment variable when triggering cron routes. Add that variable in Vercel:

```
CRON_SECRET=<same-value-as-KEEPALIVE_CRON_SECRET>
```

> Vercel Cron sends `Authorization: Bearer <CRON_SECRET>` automatically. The route validates against `KEEPALIVE_CRON_SECRET`, so set both to the same value.

### Option B — n8n (or any HTTP scheduler)

Create an **HTTP Request** node (or equivalent) with:

| Field | Value |
|-------|-------|
| Method | `GET` |
| URL | `https://<your-domain>/api/cron/supabase-keepalive` |
| Header | `Authorization: Bearer <KEEPALIVE_CRON_SECRET>` |
| Schedule | Every 3 days |

### Option C — External uptime / cron service (UptimeRobot, cron-job.org, etc.)

Configure an HTTP monitor / cron job:

- **URL**: `https://<your-domain>/api/cron/supabase-keepalive`
- **Method**: GET
- **Custom header**: `Authorization: Bearer <KEEPALIVE_CRON_SECRET>`
- **Interval**: every 3 days (or more frequently — daily is fine)

---

## Step 5 — Verify it works

After deploying, run this curl command:

```bash
export BASE_URL="https://your-domain.com"
export KEEPALIVE_CRON_SECRET="your-secret"

curl -sS -f -X GET "${BASE_URL}/api/cron/supabase-keepalive" \
  -H "Authorization: Bearer ${KEEPALIVE_CRON_SECRET}"
```

**Expected output:**
```json
{"ok":true}
```

---

## Response reference

| HTTP Status | Body | Meaning |
|-------------|------|---------|
| `200` | `{"ok":true}` | Secret valid + `SELECT 1` succeeded |
| `401` | `{"error":"unauthorized"}` | Secret missing or wrong |
| `503` | `{"error":"keepalive_not_configured"}` | `KEEPALIVE_CRON_SECRET` env var not set on server |
| `500` | `{"error":"database_unreachable"}` | Prisma query failed (check `DATABASE_URL`) |

---

## Summary checklist

- [ ] `lib/prisma.ts` exists with the Prisma singleton
- [ ] `app/api/cron/supabase-keepalive/route.ts` created
- [ ] `KEEPALIVE_CRON_SECRET` set in `.env.local` and on the hosting platform
- [ ] Scheduler configured to call the endpoint every ≤3 days with the Bearer header
- [ ] Manual `curl` test returns `{"ok":true}`
