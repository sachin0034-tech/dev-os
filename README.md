# dev-os

A structured AI-assisted development workflow for building a production-ready app, from idea to deployed product, driven by Claude Code skills and prompts. The workflow is designed so the finished app builds and runs without manual debugging.

The application target is **ContractIQ**, an AI contract review platform for NDA and MSA documents. All application code is generated inside the `contractiq/` folder.

---

## Folder Structure

```
dev-os/
├── CLAUDE.md                     # Project rules: workflow, fixed stack, conventions, definition of done
├── README.md
├── docs/
│   ├── ContractIQ_PRD.md         # Product Requirements Document
│   └── design.md                 # Design system (colors, typography, spacing, components)
└── skills/
    ├── engineering-planner/SKILL.md   # PRD → HLD + LLD
    ├── implementation-specs/SKILL.md  # HLD + LLD → specs + SQL schema + env template
    ├── frontend-setup/SKILL.md        # Scaffolds the Next.js app in contractiq/
    ├── design-system/SKILL.md         # Applies design.md to all UI code
    └── security-foundation/SKILL.md   # Scans and fixes the code, adds security services
```

Generated during the workflow (they do not exist in a fresh clone):

```
docs/engineering/hld.md, lld.md      # Stage 1
docs/specs/*.md, supabase-schema.sql # Stage 2
contractiq/                          # Stages 2-5: the app and .env.local.example
docs/security/security-plan.md       # Stage 5
```

---

## The Build Workflow

Stages are internal milestones, not approval gates. A prompt that asks for several stages runs them all, in order, in one go.

| Stage | Skill | Input | Output |
|---|---|---|---|
| 1. Engineering Plan | `/engineering-planner` | PRD | `docs/engineering/hld.md` (includes System Architecture) + `lld.md` |
| 2. Implementation Specs | `/implementation-specs` | HLD + LLD | `docs/specs/*.md` + `supabase-schema.sql` + `contractiq/.env.local.example` |
| 3. Frontend Setup | `/frontend-setup` | Specs, `docs/design.md` | `contractiq/` skeleton: Tailwind tokens, Supabase clients, middleware, placeholder routes |
| 4. Feature Implementation | (prompt) | Specs | Working features in `contractiq/` |
| 5. Security Foundation | `/security-foundation` | The built app | Fixes across the code, `lib/security/`, RLS SQL, `docs/security/security-plan.md` |
| 6. Deploy | (prompt, Netlify connector) | Secured app | Live Netlify site |
| 7. Azure AI Foundry (optional) | `skills/azure-ai-foundry/skill.md` (provided in the lab) | Working app + Azure keys | OpenAI call replaced by an Azure agent |

Every stage must leave `npm install`, `npx tsc --noEmit`, `npm run lint` and `npm run build` passing in `contractiq/` (see "Definition of Done" in `CLAUDE.md`).

---

## Fixed Stack

- **Frontend and backend:** Next.js 14 (App Router, API routes), TypeScript, Tailwind CSS
- **Database, auth, storage:** Supabase (PostgreSQL, Row Level Security)
- **AI:** OpenAI GPT-4o, server-side only
- **UI:** `docs/design.md` tokens, Inter, Lucide React icons
- **Hosting:** Netlify

## Environment variables

Copy `contractiq/.env.local.example` to `contractiq/.env.local` and fill in:
`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `OPENAI_API_KEY`, `MAX_CHAT_HISTORY`. The Azure stage adds `AZURE_API_KEY` and `AZURE_AGENT_ENDPOINT`.

## Key Rules

- Stages run in order; later stages depend on earlier outputs.
- No code is written before the specs exist.
- Always apply the design system to frontend code.
- Nothing is pushed or deployed unless you ask for it.
