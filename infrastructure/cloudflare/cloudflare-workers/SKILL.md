---
name: cloudflare-workers
description: Build and deploy static sites, full-stack web apps, edge APIs, cron jobs, and middleware on Cloudflare Workers using the cf CLI, automatic configuration, previews, and storage bindings.
license: MIT
metadata:
  author: devops-skills
  version: "1.1"
---

# Cloudflare Workers

Deploy static sites, full-stack web applications, APIs, and edge middleware to Cloudflare's global network with [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/), preview URLs, and Git-connected [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/).

## When to Use

- Deploying static sites, SPAs, and full-stack web apps (Vite, Astro, SvelteKit, React Router, Next.js with [vinext](https://vinext.dev/)).
- Building lightweight APIs, webhooks, and microservices at the edge.
- Adding middleware (auth, rate limiting, header injection) in front of origin servers.
- Running scheduled cron jobs without maintaining infrastructure.
- Serving dynamic content backed by KV, D1, R2, or Durable Objects bindings.

## Prerequisites

- Latest patch of a supported Node.js LTS release (Bun is not supported for loading [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/)).
- `"type": "module"` in `package.json`.
- Cloudflare CLI ([`cf`](https://developers.cloudflare.com/cf/)): `npm install --global cf@latest`. Importing `cf/config` also needs the local dependency (`npm install --save-dev cf@latest`, normally added by `cf init`).
- Cloudflare account (free plan supports 100,000 Worker requests/day and unlimited static asset requests).
- Authenticated via `cf auth login` locally, or `CLOUDFLARE_API_TOKEN` (+ `CLOUDFLARE_ACCOUNT_ID`) in CI.

## Quick Start

`cf` automatically detects supported frameworks and static outputs—you do not need to hand-author a configuration file to get started.

```bash
# 1. Existing supported framework project — auto-detect and configure
cf init .        # generates cloudflare.config.ts and sets up the detected framework
cf dev           # start local dev server (Local Explorer at /cdn-cgi/local/explorer)
cf auth login    # authenticate in browser (skip if CLOUDFLARE_API_TOKEN is set)
cf deploy        # build and deploy to Cloudflare Workers

# 2. Brand-new Worker project
cf init my-worker
cd my-worker
cf dev
cf deploy

# 3. Prebuilt static site directory (Hugo, Zola, MkDocs, Vite < 7, or any SSG)
npm run build    # or: hugo / zola build / mkdocs build
# Use the site’s own preview command and actual output (e.g. ./public for Hugo, ./site for MkDocs)
cf deploy ./dist # deploys static files directly as an assets-only Worker
```

You can also connect a GitHub or GitLab repository in the Cloudflare dashboard under **Workers & Pages > Create application > Workers** using [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/), which auto-configures repositories that do not have a config file yet.

> **Existing Wrangler projects:** If a repository already has `wrangler.jsonc`, `wrangler.json`, or `wrangler.toml` and no `cloudflare.config.ts`, keep using Wrangler or run `cf migrate` first rather than `cf init .`.

## Full-Stack Frameworks and Next.js

- **Vite & SPA + API apps:** `cf init .` installs `@cloudflare/vite-plugin` and configures `assets.notFoundHandling = "single-page-application"`. Add an `entrypoint` and `assets.runWorkerFirst: ["/api/*"]` when combining an SPA with Worker API routes so `/api/*` requests always reach your Worker.
- **Static sites with custom `404.html`:** Set `assets: { notFoundHandling: "404-page" }` in `cloudflare.config.ts`.
- **Next.js on Cloudflare Workers:** Use [vinext](https://vinext.dev/) ([Next.js on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)) for App Router, Pages Router, RSC, Server Actions, and SSR:

```bash
# Check Next.js compatibility and add vinext non-destructively
npx vinext check
npx vinext init
npm run dev:vinext
npm run build:vinext
npx @vinext/cloudflare deploy

# Or for Next.js static exports (output: "export")
npm run build
cf deploy ./out
```

## Essential `cf` Commands

```bash
# Local development on a custom port
cf dev --port 8788

# Build and validate without deploying (works without credentials)
cf build
cf deploy --dry-run

# Use a config that selects a separate staging Worker for this mode
cf deploy --mode staging

# Deploy a branch preview URL
cf previews deploy
cf previews deploy --preview-name feature-auth

# Manage secrets (prefer --secrets-file over passing secrets on the command line)
cf deploy --secrets-file .env.secrets
cf workers secrets update API_TOKEN --worker my-api --type secret_text --text "$API_TOKEN"
cf workers secrets list --worker my-api

# Stream live production logs (requires observability.enabled = true)
cf observability tail --worker my-api

# Inspect versions, deployments, and roll back traffic to a prior version
cf workers versions list --worker my-api
cf workers deployments list --worker my-api
cf workers deployments create --worker my-api \
  --strategy percentage \
  --versions '[{"version_id":"<VERSION_ID>","percentage":100}]'

# Regenerate .cloudflare/types/index.d.ts from cloudflare.config.ts
cf workers types

# Discover any Cloudflare API command locally
cf cli search "create a DNS record"
```

## Optional Customization (`cloudflare.config.ts`)

After `cf init .` generates `cloudflare.config.ts`, customize modes, custom domains, routes, static asset handling, observability, or bindings using typed builders from `cf/config`. Note that `cloudflare.config.ts` does not have an `assets.directory` field—static assets come from Vite's build (`@cloudflare/vite-plugin`), `cf init .`, or positional `cf deploy ./dist`.

```typescript
// cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig(({ mode }) => {
  const isStaging = mode === "staging";
  return {
    worker: {
      name: isStaging ? "my-api-staging" : "my-api",
      entrypoint,
      compatibilityDate: "2026-11-27",
      compatibilityFlags: ["nodejs_compat"],
      observability: { enabled: true },
      assets: {
        notFoundHandling: "single-page-application",
        runWorkerFirst: ["/api/*"],
      },
      // Custom domains (automatic TLS); for zone routes, import `triggers` and use triggers.fetch()
      domains: [isStaging ? "api-staging.example.com" : "api.example.com"],
      env: {
        ENVIRONMENT: bindings.text(isStaging ? "staging" : "production"),
        API_VERSION: bindings.text("v2"),
        API_TOKEN: bindings.secret(),
      },
    },
  };
});
```

## Worker Examples

### Basic API Router

```typescript
// src/index.ts
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);

    switch (url.pathname) {
      case "/api/health":
        return Response.json({
          status: "healthy",
          env: env.ENVIRONMENT,
          timestamp: new Date().toISOString(),
        });

      case "/api/data": {
        if (request.method !== "POST") {
          return new Response("Method Not Allowed", { status: 405 });
        }
        const body = await request.json();
        // Process in the background after returning the response
        ctx.waitUntil(logToAnalytics(body));
        return Response.json({ received: true });
      }

      default:
        return new Response("Not Found", { status: 404 });
    }
  },
} satisfies ExportedHandler<Env>;

async function logToAnalytics(data: unknown): Promise<void> {
  await fetch("https://analytics.example.com/ingest", {
    method: "POST",
    body: JSON.stringify(data),
    headers: { "Content-Type": "application/json" },
  });
}
```

### Middleware: Rate Limiting with KV

```typescript
// src/rate-limiter.ts
export default {
  async fetch(request, env) {
    const ip = request.headers.get("CF-Connecting-IP") || "unknown";
    const key = `ratelimit:${ip}`;
    const windowSeconds = 60;
    const maxRequests = 100;

    const current = parseInt((await env.RATE_LIMIT_KV.get(key)) || "0", 10);

    if (current >= maxRequests) {
      return new Response("Too Many Requests", {
        status: 429,
        headers: { "Retry-After": String(windowSeconds) },
      });
    }

    await env.RATE_LIMIT_KV.put(key, String(current + 1), {
      expirationTtl: windowSeconds,
    });

    const originUrl = new URL(request.url);
    return fetch(new Request(env.ORIGIN_URL + originUrl.pathname, request));
  },
} satisfies ExportedHandler<Env>;
```

## KV Storage Binding

Add a KV binding under `worker.env` in `cloudflare.config.ts` (omit `id` to let `cf deploy` provision a namespace automatically):

```typescript
// cloudflare.config.ts (excerpt)
env: {
  MY_KV: bindings.kv({ id: "abc123def456" }),
},
```

```typescript
// KV operations in a Worker
await env.MY_KV.put("session:abc", JSON.stringify({ user: "alice" }), {
  expirationTtl: 3600,
});
const session = await env.MY_KV.get("session:abc", "json");
const list = await env.MY_KV.list({ prefix: "session:", limit: 100 });
await env.MY_KV.delete("session:abc");
```

```bash
# KV CLI operations (add --local to key commands for local development)
cf kv namespaces create --title MY_KV
cf kv namespaces list
cf kv keys put "config:feature-flags" --namespace-id abc123def456 --body '{"darkMode":true}'
cf kv keys get "config:feature-flags" --namespace-id abc123def456 --text
cf kv keys list --namespace-id abc123def456 --prefix "config:"
```

## D1 Database Binding

Add a D1 binding under `worker.env` in `cloudflare.config.ts`:

```typescript
// cloudflare.config.ts (excerpt)
env: {
  DB: bindings.d1({ name: "my-app", id: "xxxx-yyyy-zzzz" }),
},
```

```typescript
// Parameterized query, insert, and batch in a Worker
const { results } = await env.DB.prepare(
  "SELECT id, name, email FROM users WHERE active = ? LIMIT ?"
)
  .bind(1, 50)
  .all();

await env.DB.prepare("INSERT INTO users (name, email) VALUES (?, ?)")
  .bind("Alice", "alice@example.com")
  .run();

await env.DB.batch([
  env.DB.prepare("UPDATE users SET active = 0 WHERE last_login < ?").bind("2025-01-01"),
  env.DB.prepare("DELETE FROM sessions WHERE expires_at < ?").bind(Date.now()),
]);
```

```bash
# D1 CLI operations
cf d1 create --name my-app
cf d1 list
cf d1 migrations apply <DATABASE_ID> --local     # apply ./migrations/*.sql locally
cf d1 migrations apply <DATABASE_ID>             # apply migrations to remote DB
cf d1 query <DATABASE_ID> --sql "SELECT * FROM users LIMIT 10"
cf d1 raw <DATABASE_ID> --sql "SELECT 1" --local # use `raw` for local SQL queries
```

## Cron Triggers

Import `triggers` from `cf/config`, declare schedules with `triggers.scheduled()` in `cloudflare.config.ts` and export a `scheduled` handler:

```typescript
// cloudflare.config.ts (excerpt)
triggers: [
  triggers.scheduled({ schedule: "0 */6 * * *" }),  // Every 6 hours
  triggers.scheduled({ schedule: "0 0 * * MON" }),  // Mondays at midnight UTC
],
```

```typescript
// src/index.ts — scheduled handler
export default {
  async scheduled(controller, env, ctx) {
    if (controller.cron === "0 */6 * * *") {
      ctx.waitUntil(cleanupExpiredSessions(env));
    }
  },
  async fetch() {
    return new Response("OK");
  },
} satisfies ExportedHandler<Env>;
```

## Durable Objects

Import `exports` and `bindings` from `cf/config`. Declare SQLite-backed Durable Objects under `worker.exports` and bind them under `worker.env` (or access same-Worker classes via `ctx.exports` with `compatibilityFlags: ["enable_ctx_exports"]`):

```typescript
// cloudflare.config.ts (excerpt)
exports: {
  Counter: exports.durableObject({ storage: "sqlite" }),
},
env: {
  COUNTER: bindings.durableObject({ worker: "my-api", exportName: "Counter" }),
},
```

```typescript
// src/index.ts
import { DurableObject } from "cloudflare:workers";

export class Counter extends DurableObject {
  async increment(): Promise<number> {
    const next = ((await this.ctx.storage.get<number>("count")) ?? 0) + 1;
    await this.ctx.storage.put("count", next);
    return next;
  }
}

export default {
  async fetch(_request, env) {
    const stub = env.COUNTER.get(env.COUNTER.idFromName("global-counter"));
    return Response.json({ count: await stub.increment() });
  },
} satisfies ExportedHandler<Env>;
```

## CI/CD with GitHub Actions

Run `cf init .` locally and commit `cloudflare.config.ts`, the package manifest and the lockfile before configuring CI. Store `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` as repository secrets (see [Use `cf` in CI](https://developers.cloudflare.com/cf/ci/)).

```yaml
# .github/workflows/deploy.yml
name: Deploy to Cloudflare Workers
on:
  pull_request:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      CF_SEND_TELEMETRY: "false"
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npx cf build
      - run: npx cf deploy --prebuilt --dry-run
      - if: github.event_name == 'push'
        run: npx cf deploy --prebuilt
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

For static sites without a supported build tool, even after `cf init .`, use the site’s own build command and `npx cf deploy ./dist` (replace `dist` with the actual output directory). For trusted PRs, use `npx cf previews deploy ./dist` for those static builds, or `npx cf previews deploy` for configured framework projects.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Cannot use import statement outside a module` | Missing ESM config in `package.json` | Add `"type": "module"` to `package.json` |
| `cloudflare.config.ts loading is not supported on Bun` | Running `cf` under Bun | Use the latest patch of a supported Node.js LTS release |
| `/api/*` returns `index.html` in an SPA | `notFoundHandling: "single-page-application"` intercepts browser navigations | Add `runWorkerFirst: ["/api/*"]` under `worker.assets` |
| Prebuilt deploy rejects a mode mismatch | The requested mode differs from the recorded build mode | Omit `--mode` on `cf deploy --prebuilt` to reuse the recorded mode |
| `Error 1101: Worker threw exception` | Unhandled error in `fetch` handler | Wrap handler in `try/catch`; enable `observability: { enabled: true }` and run `cf observability tail --worker <name>` |
| `Env` types missing in TypeScript | Dot-prefixed `.cloudflare/` excluded by wildcard `include` | Run `cf workers types` and include `.cloudflare/types` in `tsconfig.json` |
| Secret missing in deployed Worker | Secret not uploaded for that Worker/mode | Deploy with `cf deploy --secrets-file .env.secrets` or verify via `cf workers secrets list --worker <name>` |

## Related Skills

- [cloudflare-pages](../cloudflare-pages/) - Existing Cloudflare Pages projects and Pages Functions
- [cloudflare-r2](../cloudflare-r2/) - Object storage at the edge
- [cloudflare-zero-trust](../cloudflare-zero-trust/) - Protect Worker endpoints with Access
