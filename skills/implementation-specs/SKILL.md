---
name: implementation-specs
description: >
  Takes the HLD and LLD produced by the engineering-planner skill
  (docs/engineering/hld.md and docs/engineering/lld.md) and expands them into a full set
  of granular, runnable implementation specification files. Use this skill after engineering-planner has
  finished — it is the second step before any coding begins. Trigger when the user
  says things like "generate implementation specs", "create detailed specs from the
  plan", "I need the Supabase SQL schema", "give me the auth flow spec", "break down
  the engineering plan into buildable specs", or "what do I need to start building".
---

## Input

`docs/engineering/hld.md` and `docs/engineering/lld.md` (or the paths the user gives). Read `CLAUDE.md` too: its Fixed Stack and Conventions apply to every spec.
---

## Steps

1. **Read** `CLAUDE.md`, the HLD and the LLD in full.
2. **Identify** every distinct concern in the plan — features, integrations, user roles, data models, flows, infrastructure decisions, etc.
3. **Decide** what spec files are needed based on what the plan contains. Do not use a fixed list — derive the right set of files from the plan itself.
4. **Generate** each spec file inside `docs/specs/`, numbered in build order (`01-auth.md`, `02-contract-upload.md`, ...). Each spec lists its dependencies on other specs, the exact files to create under `contractiq/` (no `src/`), API routes, edge cases and acceptance criteria.
5. **Do not** ask clarifying questions — all decisions are already captured in the plan.

---

## Principles for generating specs

Each spec file you create must be:

- **Self-contained** — a developer can read it alone and know exactly what to build
- **Concrete** — no vague statements, no "TBD", no "as needed"
- **Runnable where applicable** — SQL must execute, API contracts must be precise, env vars must be real

Use your judgment on how to split concerns. Some features may warrant their own file; others may combine naturally. The goal is that every meaningful concern in the engineering plan has a corresponding spec that makes it unambiguous to implement.

---

## Always include: `docs/specs/supabase-schema.sql`

Regardless of what other specs you generate, always produce this file. It must be a single SQL file that can be pasted directly into the **Supabase SQL Editor** and run on a fresh project without errors.

The SQL must cover everything the plan specifies:
- Extensions
- Custom enums and types
- All tables (in dependency order) with columns, types, constraints, and defaults
- Foreign keys
- Indexes
- `updated_at` auto-update triggers for every table that has that column
- Row Level Security enabled on every table + all RLS policies derived from the auth and role decisions in the plan
- Storage bucket creation and policies (if the plan includes file storage); the bucket is **private** and its size limit is 10 MB
- A `rate_limit_events` table (`id uuid`, `user_id uuid` references `auth.users` on delete cascade, `action text`, `created_at timestamptz`), an index on `(user_id, action, created_at desc)`, RLS enabled and **no** user policies (service role only). `/security-foundation` relies on it
- A trigger that creates the app's profile row when a user signs up in `auth.users`, if the plan has a profiles table
- `create ... if not exists` / `drop policy if exists` so the file is safe to re-run

Table and column names in this file are the single source of truth: every spec and all later code must use them verbatim.

---

## Always include: `contractiq/.env.local.example`

Regardless of what other specs you generate, always produce this file at `contractiq/.env.local.example` (create the `contractiq/` folder if it does not exist yet; never delete it if it does).

It must list every environment variable the app needs, using the **canonical names from `CLAUDE.md`**. For each variable include an inline comment explaining what it is and where to get it.

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=            # Supabase project URL: Project Settings > API
NEXT_PUBLIC_SUPABASE_ANON_KEY=       # Supabase legacy "anon public" key: Project Settings > API Keys
SUPABASE_SERVICE_ROLE_KEY=           # SERVER ONLY. Supabase "service_role" key: Project Settings > API Keys

# OpenAI
OPENAI_API_KEY=                      # SERVER ONLY. OpenAI API key: platform.openai.com > API keys

# App limits
MAX_CHAT_HISTORY=100                 # Max chat messages sent to the model
```

Rules:
- Values must be empty, except defaults such as `MAX_CHAT_HISTORY=100`
- Group variables by service with a `# ServiceName` comment header
- Mark variables that must never be exposed to the browser with `SERVER ONLY`
- Never add `NEXT_PUBLIC_` to a secret. Do not rename the variables above or invent alternatives (for example never `OPEN_API_KEY`)
- Add any further variable a spec genuinely needs, nothing else

---

## Conventions every spec must encode

- Folder layout, file names and import alias exactly as in `CLAUDE.md` (no `src/`, `@/*` maps to `contractiq/`)
- Supabase clients: `lib/supabase/client.ts`, `server.ts`, `admin.ts`, `middleware.ts` (already scaffolded by `/frontend-setup`; specs reuse them and never recreate them)
- Auth: `app/api/auth/login/route.ts`, `app/api/auth/logout/route.ts` (server-side Supabase calls), signup via Supabase, protected routes in `middleware.ts`, `app/auth/callback/route.ts` to exchange the auth code for a session, and a "check your email" state on signup
- Every API route: Zod validation, auth check first, error shape `{ error: { code, message } }`, no stack traces
- PDF text extraction with `pdf-parse` (import `pdf-parse/lib/pdf-parse.js`), run server-side only
- UI: Tailwind semantic tokens from `contractiq/tailwind.config.ts` (see `docs/design.md`); no raw hex values
- Every screen spec lists its loading, empty and error states

---

## After generating all files

Print a summary listing:
- Each file created with its path
- One sentence describing what it specifies
