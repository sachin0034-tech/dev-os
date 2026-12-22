# Project Guide

This project uses a structured workflow to go from a product idea (ContractIQ) to a fully built, secured and deployed app, driven only by prompts. Treat the stages below as internal milestones, not approval gates. When one prompt requests work spanning multiple stages, complete all requested stages in order and deliver the end result in the same run.

The app must work **without manual debugging**. Follow the Fixed Stack, Conventions and Definition of Done sections exactly; they exist so that every stage produces code that compiles and runs.

---

## Project Root: `contractiq/`

All application code lives inside the `contractiq/` folder at the repo root (the Next.js app, `app/`, `components/`, `lib/`, `types/`, `supabase/`, tests, `package.json`, configs, `.env.local.example`). Never create app code, config, or `.env*` files outside it, except `netlify.toml` (repo root, see Stage 6). Run all commands (install, dev, test, build) from `contractiq/`. Planning docs (`docs/engineering/`, `docs/specs/`, `docs/security/`, `docs/design.md`) stay in the repo-root `docs/` folder.

Whenever `contractiq/` already exists, extend it. Never delete or recreate it.

Target layout (there is **no `src/` directory**; the `@/*` import alias points at the `contractiq/` root):

```
contractiq/
├── app/
│   ├── (auth)/{login,signup}/
│   ├── (dashboard)/dashboard/
│   ├── api/
│   ├── globals.css
│   └── layout.tsx
├── components/{ui,shared}/
├── lib/{supabase,utils,security}/
├── types/
├── styles/
├── public/
├── supabase/
├── middleware.ts
├── .env.local.example
├── .gitignore
├── next.config.mjs
├── tailwind.config.ts
└── package.json
```

---

## Fixed Stack (never substitute, never ask)

| Layer | Choice |
|---|---|
| Framework | Next.js **14.2.x** App Router, TypeScript strict. Config file is `next.config.mjs` (Next 14 does not support `next.config.ts`) |
| Styling | Tailwind CSS 3.4 with design tokens from `docs/design.md`; icons from `lucide-react` |
| Database / Auth / Storage | Supabase via `@supabase/supabase-js` + `@supabase/ssr` |
| AI | OpenAI GPT-4o via the `openai` SDK, called **server-side only** |
| Validation | Zod |
| PDF text | `pdf-parse` (import `pdf-parse/lib/pdf-parse.js`, and keep it in `experimental.serverComponentsExternalPackages`) |
| Hosting | Netlify (deploys from GitHub) |
| Optional AI agent | Azure AI Foundry agent (Stage 7 only, replaces the OpenAI call) |

## Conventions (all stages must follow)

- **Supabase clients** live in `lib/supabase/`: `client.ts` exports `createClient()` (browser), `server.ts` exports `createClient()` (server, cookie-based), `admin.ts` exports `createAdminClient()` (service role, server only), `middleware.ts` exports `updateSession()`.
- **Environment variables** (canonical names, use these exactly): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` (server only), `OPENAI_API_KEY` (server only), `MAX_CHAT_HISTORY`. Stage 7 adds `AZURE_API_KEY` and `AZURE_AGENT_ENDPOINT` (server only). Only the two Supabase public values may carry `NEXT_PUBLIC_`.
- The env template is `contractiq/.env.local.example` (empty values, inline comments, grouped by service). The real file is `contractiq/.env.local`, which is git-ignored. Never invent values and never commit secrets.
- **Auth** is Supabase email + password. Protected routes are enforced in `middleware.ts`. Login and logout go through `app/api/auth/login/route.ts` and `app/api/auth/logout/route.ts`. `app/auth/callback/route.ts` exchanges the Supabase auth code for a session (used by email confirmation and redirect URLs). The signup screen must handle the "check your email" state when Supabase requires email confirmation.
- **API routes** return `{ error: { code, message } }` on failure, never stack traces, and validate input with Zod.
- **Design:** every UI element uses tokens from `docs/design.md` via `/design-system`: Inter (Inter Display is not on Google Fonts, so `Inter` is loaded with `next/font/google`) and primary blue `#115ACB`, mapped as named Tailwind tokens. No hardcoded hex values in components.
- `supabase-schema.sql` is the single source of truth for the database. Application code must use exactly its table and column names.

## Definition of Done (applies to Stages 3, 4, 5 and 7)

Do not report a stage complete until, from `contractiq/`:
1. `npm install` succeeds.
2. `npx tsc --noEmit` reports no errors.
3. `npm run lint` reports no errors.
4. `npm run build` succeeds.

If any check fails, fix it and re-run before continuing. Do not leave `TODO` comments or placeholder implementations.

---

## Core Rule: Complete the Requested Workflow

Do not stop for approval between stages or features. Continue through every stage needed to fulfill the prompt, using outputs from earlier stages as inputs to later ones. Ask a single, consolidated clarifying question only when a missing decision genuinely blocks implementation (for example a credential only the user has); otherwise use sensible defaults and state them in the final summary. Do not perform external or irreversible actions, such as pushing to GitHub or deploying to production, unless the user explicitly requested them.

---

## The Build Workflow

### Stage 1 — Engineering Plan
**Skill:** `/engineering-planner`
**Input:** `docs/ContractIQ_PRD.md` (or a PRD from the user)
**Output:** `docs/engineering/hld.md` + `docs/engineering/lld.md`

Regenerate both documents from the PRD every time. Ignore any `docs/engineering/` files that already exist.
- `hld.md` — high-level design. Must include a dedicated **System Architecture** section (Mermaid architecture diagram of frontend, backend, database, AI/LLM, third-party services and hosting; component responsibilities; request/data flow between layers; deployment architecture), plus the stack, flows, database design, API spec, and the folder structure above
- `lld.md` — low-level design with one detailed block per feature (user flow, DB schema, DB tasks, API routes, state management, component spec, design, and edge cases)

The Fixed Stack and Conventions above are already decided. Do not ask about them and do not deviate from them.

---

### Stage 2 — Implementation Specs
**Skill:** `/implementation-specs`
**Input:** `docs/engineering/hld.md` and `docs/engineering/lld.md`
**Output:** `docs/specs/` (one numbered spec per feature) + `docs/specs/supabase-schema.sql` + `contractiq/.env.local.example`

Always includes:
- `docs/specs/supabase-schema.sql` — paste-and-run SQL for the Supabase SQL Editor (tables, RLS policies, indexes, triggers, storage bucket, `rate_limit_events`)
- `contractiq/.env.local.example` — every environment variable the app needs, grouped by service

---

### Stage 3 — Frontend Setup
**Skill:** `/frontend-setup`
**Input:** Specs from Stage 2, `docs/design.md`
**Output:** Working Next.js 14 skeleton in `contractiq/` (folders, Tailwind design tokens, Supabase clients, middleware, placeholder routes, dependencies installed)

Do not ask where to create the project; it is always `contractiq/`. Must pass the Definition of Done.

---

### Stage 4 — Feature Implementation
**Input:** `docs/specs/*.md`, `docs/engineering/*.md`
**Process:** Read all specs, identify feature dependencies, then build in dependency order.

Work through all features in the same run. Do not ask for confirmation between features. Implement loading, error and empty states for every screen, and validation for every API route. Must pass the Definition of Done. Write tests only if the user asks for them; if asked, add unit tests for utilities and API route tests and run them to green.

> **Always apply `/design-system` when writing any frontend code.** All colors, spacing, typography, and component styles must come from `docs/design.md`.

---

### Stage 5 — Security Foundation
**Skill:** `/security-foundation`
**Input:** The implemented app, plus all engineering docs and specs
**Output:** `docs/security/security-plan.md` + `contractiq/supabase/rls-policies.sql` + `contractiq/lib/security/` and fixes applied across the codebase

Scan the existing code, fix every vulnerability found, and add the security services. Must pass the Definition of Done afterwards, and the existing features must still work.

---

### Stage 6 — Deploy
**Input:** Secured codebase from Stage 5
**Output:** Live Netlify deployment

Run only when the user requests deployment.
1. Check that required environment variables are configured; report missing values without exposing secrets.
2. Run `npm run dev` briefly to confirm startup, then `npm run build`; fix build errors without changing app logic.
3. Ensure `netlify.toml` exists at the **repo root**, because the app lives in a subfolder:
   ```toml
   [build]
     base = "contractiq"
     command = "npm run build"
     publish = ".next"
   ```
4. Push to GitHub and deploy with the Netlify connector only when requested, setting all server and public environment variables on the Netlify site.
5. Verify the production URL and report which Supabase Auth URLs (Site URL and redirect URLs) the user must update.

---

### Stage 7 — Azure AI Foundry Integration (optional)
**Skill:** `skills/azure-ai-foundry/skill.md` (supplied separately in the lab; not part of the starter repo)
**Input:** Working app, `AZURE_API_KEY`, `AZURE_AGENT_ENDPOINT`

Run only when the user requests it. Replace the OpenAI call pipeline with the Azure agent, add the two variables to `contractiq/.env.local.example`, keep all other routes and security controls intact, and pass the Definition of Done.

---

## Skills Reference

| Skill | Command | What it does |
|---|---|---|
| Engineering Planner | `/engineering-planner` | PRD → `docs/engineering/hld.md` + `docs/engineering/lld.md` |
| Implementation Specs | `/implementation-specs` | Engineering docs → `docs/specs/*` + `supabase-schema.sql` + `contractiq/.env.local.example` |
| Frontend Setup | `/frontend-setup` | Scaffolds the Next.js 14 app in `contractiq/` |
| Design System | `/design-system` | Enforces `docs/design.md` on all UI code |
| Security Foundation | `/security-foundation` | Scans and fixes the codebase, adds `lib/security/`, RLS and the security plan |

---

## Docs Reference

| File | Created by | Purpose |
|---|---|---|
| `docs/engineering/hld.md` | `/engineering-planner` | High-level design: architecture, flows, DB design, API spec |
| `docs/engineering/lld.md` | `/engineering-planner` | Low-level design: per-feature flows, DB, API, components, edge cases |
| `docs/specs/*.md` | `/implementation-specs` | Granular specs derived from the engineering docs |
| `docs/specs/supabase-schema.sql` | `/implementation-specs` | Run in the Supabase SQL Editor to create all tables |
| `contractiq/.env.local.example` | `/implementation-specs` | All environment variables; copy to `.env.local` and fill in |
| `docs/security/security-plan.md` | `/security-foundation` | Security controls, findings and fixes |

---

## Key Constraints

- **Preserve stage order and dependencies** when the requested work spans multiple stages; stages are not approval gates.
- **Do not request approval after each stage or feature.** Complete the requested workflow and give one concise end-of-run summary.
- **Never write feature code before the required specs exist.** Generate missing prerequisite specs as part of the same requested workflow, then continue.
- **Never switch the Fixed Stack, rename the canonical environment variables, or move code outside `contractiq/`.**
- **Never push, deploy, or perform other external or irreversible actions unless explicitly requested.**
