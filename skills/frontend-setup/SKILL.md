---
name: frontend-setup
description: >
  Scaffolds the ContractIQ Next.js 14 (App Router) foundation inside the contractiq/ folder:
  TypeScript, Tailwind CSS wired to the design tokens in docs/design.md, Supabase clients,
  auth middleware, placeholder routes, and an env template, then installs dependencies and
  verifies typecheck, lint and build all pass. Use when the user asks to set up the frontend,
  scaffold the app, bootstrap Next.js, or start the project. Never asks questions: the folder,
  stack and files are fixed.
---

# Frontend Setup Skill

Scaffold the app skeleton into `contractiq/` (at the repo root). The result must install, typecheck, lint, build and run with **zero manual fixes**. This is a skeleton only: no feature logic. Feature screens are built later from `docs/specs/`.

## Rules

- **Do not ask any question.** The folder is always `contractiq/`. The stack is fixed (see `CLAUDE.md` > Fixed Stack): Next.js 14.2.15, TypeScript, Tailwind 3.4, Supabase, no `src/` directory.
- **Never delete or recreate `contractiq/`.** If it exists (for example `.env.local.example` was already written by `/implementation-specs`), keep its existing `.env.local.example` and `.env.local`, write every other file below, and merge any extra dependencies from the specs into `package.json` (keep the pinned versions here).
- Write the files **exactly as shown**. They were verified to pass `tsc`, `next lint` and `next build`. Do not "improve" versions, rename token classes or change config file names (`next.config.mjs` is required: Next 14 does not load `next.config.ts`).
- Apply `/design-system`: read `docs/design.md`. If it differs from the tokens in `tailwind.config.ts` below, `docs/design.md` wins; update the tokens, keeping the same token names.
- Server Components cannot take event handlers (`onClick`, `onMouseOver`, ...). Use Tailwind `hover:` classes, and add `'use client'` only to components that need state, effects or browser events.
- If `docs/specs/` lists extra routes or folders, create those folders too (empty, with `.gitkeep`).

## Step 1: Create the folders

Create these directories under `contractiq/` (each empty one gets an empty `.gitkeep` file): `components/ui`, `components/shared`, `lib/security`, `styles`, `public`, `supabase`.

## Step 2: Write the files

### `contractiq/package.json`

```json
{
  "name": "contractiq",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@supabase/ssr": "^0.5.2",
    "@supabase/supabase-js": "^2.45.4",
    "clsx": "^2.1.1",
    "lucide-react": "^0.446.0",
    "next": "14.2.15",
    "openai": "^4.67.3",
    "pdf-parse": "1.1.1",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "tailwind-merge": "^2.5.3",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@types/node": "^20",
    "@types/pdf-parse": "^1.1.4",
    "@types/react": "^18",
    "@types/react-dom": "^18",
    "autoprefixer": "^10.4.20",
    "eslint": "^8",
    "eslint-config-next": "14.2.15",
    "postcss": "^8.4.47",
    "tailwindcss": "^3.4.13",
    "typescript": "^5"
  }
}
```

### `contractiq/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "es2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

### `contractiq/next.config.mjs`

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  poweredByHeader: false,
  experimental: {
    serverComponentsExternalPackages: ['pdf-parse'],
  },
};

export default nextConfig;
```

### `contractiq/postcss.config.mjs`

```js
/** @type {import('postcss-load-config').Config} */
const config = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};

export default config;
```

### `contractiq/.eslintrc.json`

```json
{
  "extends": "next/core-web-vitals"
}
```

### `contractiq/.gitignore`

```bash
# dependencies
node_modules

# next.js
.next
out
next-env.d.ts

# env files (never commit secrets)
.env
.env.local
.env*.local

# misc
.DS_Store
*.tsbuildinfo
npm-debug.log*
```

### `contractiq/.env.local.example`

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=            # Supabase project URL: Project Settings > API
NEXT_PUBLIC_SUPABASE_ANON_KEY=       # Supabase legacy "anon public" key: Project Settings > API Keys
SUPABASE_SERVICE_ROLE_KEY=           # SERVER ONLY. Supabase "service_role" key: Project Settings > API Keys

# OpenAI
OPENAI_API_KEY=                      # SERVER ONLY. OpenAI API key: platform.openai.com > API keys

# App limits
MAX_CHAT_HISTORY=100                 # Max chat messages sent to the model
```

### `contractiq/tailwind.config.ts`

```ts
import type { Config } from 'tailwindcss'

// All values come from docs/design.md. Components use the semantic tokens
// (surface-*, content-*, border-*, brand, success, danger, warning, accent).
// The primitive scales below only exist to define those tokens.
const config: Config = {
  content: [
    './app/**/*.{ts,tsx}',
    './components/**/*.{ts,tsx}',
    './lib/**/*.{ts,tsx}',
  ],
  theme: {
    extend: {
      colors: {
      primary: {
        50: '#E7EFFC',
        100: '#B6CFF5',
        200: '#92B7F0',
        300: '#6196EA',
        400: '#89B7FF',
        500: '#115ACB',
        600: '#0044AE',
        700: '#0D469E',
        800: '#0A367B',
        900: '#082A5E',
      },
      grey: {
        25: '#FAFAFA',
        50: '#F0F0F1',
        100: '#DADADB',
        200: '#C1C2C3',
        300: '#8F9193',
        400: '#5E6062',
        500: '#4A4C4F',
        600: '#2C2F32',
        700: '#25272B',
        800: '#151719',
        900: '#070A0E',
      },
      green: {
        50: '#E7F6E7',
        100: '#B6E2B4',
        200: '#92D490',
        300: '#61C05E',
        400: '#42B43E',
        500: '#13A10E',
        600: '#11930D',
        700: '#0D720A',
        800: '#0A5908',
        900: '#084406',
      },
      red: {
        50: '#FAEBEB',
        100: '#F1C0C1',
        200: '#EAA2A3',
        300: '#E0777A',
        400: '#DA5D60',
        500: '#D13438',
        600: '#BE2F33',
        700: '#942528',
        800: '#731D1F',
        900: '#581618',
      },
      yellow: {
        50: '#FFF9F0',
        100: '#FFF2E0',
        200: '#FFE3BD',
        300: '#FFD294',
        400: '#FFC16B',
        500: '#FFAA33',
        600: '#FA9200',
        700: '#DB8000',
        800: '#B36800',
        900: '#854D00',
      },
      violet: {
        50: '#F7F0FF',
        100: '#F2E5FF',
        200: '#E3C7FF',
        300: '#D1A3FF',
        400: '#B870FF',
        500: '#7F00FF',
        600: '#7000E0',
        700: '#6600CC',
        800: '#5700AD',
        900: '#380070',
      },
      orange: {
        50: '#FFF4F0',
        100: '#FFE9E0',
        200: '#FFD3C2',
        300: '#FFBA9E',
        400: '#FF956B',
        500: '#FF4405',
        600: '#E63900',
        700: '#D63D00',
        800: '#B33300',
        900: '#802400',
      },
        // Semantic tokens (use these in components)
        surface: {
          page: '#FAFAFA',
          card: '#FFFFFF',
          subtle: '#F0F0F1',
        },
        content: {
          primary: '#070A0E',
          secondary: '#4A4C4F',
          disabled: '#8F9193',
          inverse: '#FFFFFF',
        },
        line: {
          DEFAULT: '#DADADB',
          strong: '#C1C2C3',
        },
        brand: {
          DEFAULT: '#115ACB',
          hover: '#0044AE',
          active: '#0D469E',
          subtle: '#E7EFFC',
        },
        success: { DEFAULT: '#13A10E', subtle: '#E7F6E7' },
        danger: { DEFAULT: '#D13438', hover: '#BE2F33', subtle: '#FAEBEB' },
        warning: { DEFAULT: '#FFAA33', subtle: '#FFF9F0' },
        accent: { DEFAULT: '#7F00FF', subtle: '#F7F0FF' },
      },
      fontFamily: {
        sans: ['var(--font-inter)', '"Inter Display"', 'Inter', 'system-ui', 'sans-serif'],
      },
      fontSize: {
        h1: ['48px', { lineHeight: '56px', fontWeight: '700' }],
        h2: ['36px', { lineHeight: '44px', fontWeight: '700' }],
        h3: ['30px', { lineHeight: '38px', fontWeight: '600' }],
        h4: ['28px', { lineHeight: '36px', fontWeight: '600' }],
        h5: ['24px', { lineHeight: '32px', fontWeight: '500' }],
        'body-lg': ['16px', { lineHeight: '24px', fontWeight: '500' }],
        'body-sm': ['12px', { lineHeight: '18px', fontWeight: '400' }],
      },
      borderRadius: {
        badge: '4px',
        button: '6px',
        input: '6px',
        card: '8px',
        modal: '12px',
      },
      transitionDuration: {
        fast: '150ms',
        panel: '250ms',
      },
    },
  },
  plugins: [],
}

export default config
```

### `contractiq/app/globals.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  html {
    -webkit-font-smoothing: antialiased;
  }
  body {
    @apply bg-surface-page font-sans text-body-lg text-content-primary;
  }
  :focus-visible {
    @apply outline-none ring-2 ring-brand ring-offset-2;
  }
}
```

### `contractiq/app/layout.tsx`

```tsx
import type { Metadata } from 'next'
import { Inter } from 'next/font/google'
import './globals.css'

const inter = Inter({ subsets: ['latin'], variable: '--font-inter', display: 'swap' })

export const metadata: Metadata = {
  title: 'ContractIQ',
  description: 'AI contract review for NDA and MSA documents',
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={inter.variable}>
      <body>{children}</body>
    </html>
  )
}
```

### `contractiq/app/page.tsx`

```tsx
import Link from 'next/link'

export default function Home() {
  return (
    <main className="mx-auto flex min-h-screen max-w-3xl flex-col items-center justify-center gap-6 px-6 text-center">
      <h1 className="text-h2 text-content-primary">ContractIQ</h1>
      <p className="text-body-lg text-content-secondary">
        Upload a contract and get every key clause, with page citations and confidence scores.
      </p>
      <div className="flex gap-4">
        <Link
          href="/signup"
          className="rounded-button bg-brand px-6 py-3 text-body-lg text-content-inverse transition-colors duration-fast hover:bg-brand-hover"
        >
          Get started
        </Link>
        <Link
          href="/login"
          className="rounded-button border border-line bg-surface-card px-6 py-3 text-body-lg text-content-primary transition-colors duration-fast hover:bg-surface-subtle"
        >
          Log in
        </Link>
      </div>
    </main>
  )
}
```

### `contractiq/app/(auth)/login/page.tsx`

```tsx
export default function LoginPage() {
  return (
    <main className="flex min-h-screen items-center justify-center px-6">
      <div className="w-full max-w-md rounded-card border border-line bg-surface-card p-8">
        <h1 className="text-h5 text-content-primary">Log in</h1>
        <p className="mt-2 text-body-sm text-content-secondary">This screen is built in the feature implementation stage.</p>
      </div>
    </main>
  )
}
```

### `contractiq/app/(auth)/signup/page.tsx`

```tsx
export default function SignupPage() {
  return (
    <main className="flex min-h-screen items-center justify-center px-6">
      <div className="w-full max-w-md rounded-card border border-line bg-surface-card p-8">
        <h1 className="text-h5 text-content-primary">Create your account</h1>
        <p className="mt-2 text-body-sm text-content-secondary">This screen is built in the feature implementation stage.</p>
      </div>
    </main>
  )
}
```

### `contractiq/app/(dashboard)/dashboard/page.tsx`

```tsx
export default function DashboardPage() {
  return (
    <main className="flex min-h-screen items-center justify-center px-6">
      <div className="w-full max-w-md rounded-card border border-line bg-surface-card p-8">
        <h1 className="text-h5 text-content-primary">Dashboard</h1>
        <p className="mt-2 text-body-sm text-content-secondary">This screen is built in the feature implementation stage.</p>
      </div>
    </main>
  )
}
```

### `contractiq/middleware.ts`

```ts
import { type NextRequest } from 'next/server'
import { updateSession } from '@/lib/supabase/middleware'

export async function middleware(request: NextRequest) {
  return updateSession(request)
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp|ico)$).*)'],
}
```

### `contractiq/lib/supabase/middleware.ts`

```ts
import { createServerClient, type CookieOptions } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

const PROTECTED_PREFIXES = ['/dashboard', '/contracts', '/chat', '/settings', '/profile']
const AUTH_ROUTES = ['/login', '/signup']

export async function updateSession(request: NextRequest) {
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL
  const anonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY

  // Without credentials the app still renders; protected routes simply redirect to /login.
  if (!url || !anonKey) {
    const { pathname } = request.nextUrl
    if (PROTECTED_PREFIXES.some((p) => pathname.startsWith(p))) {
      return NextResponse.redirect(new URL('/login', request.url))
    }
    return NextResponse.next({ request })
  }

  let response = NextResponse.next({ request })

  const supabase = createServerClient(url, anonKey, {
    cookies: {
      getAll() {
        return request.cookies.getAll()
      },
      setAll(cookiesToSet: { name: string; value: string; options: CookieOptions }[]) {
        cookiesToSet.forEach(({ name, value }) => request.cookies.set(name, value))
        response = NextResponse.next({ request })
        cookiesToSet.forEach(({ name, value, options }) => response.cookies.set(name, value, options))
      },
    },
  })

  const {
    data: { user },
  } = await supabase.auth.getUser()

  const { pathname } = request.nextUrl

  if (!user && PROTECTED_PREFIXES.some((p) => pathname.startsWith(p))) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  if (user && AUTH_ROUTES.some((p) => pathname.startsWith(p))) {
    return NextResponse.redirect(new URL('/dashboard', request.url))
  }

  return response
}
```

### `contractiq/lib/supabase/client.ts`

```ts
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

### `contractiq/lib/supabase/server.ts`

```ts
import { createServerClient, type CookieOptions } from '@supabase/ssr'
import { cookies } from 'next/headers'

export function createClient() {
  const cookieStore = cookies()

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet: { name: string; value: string; options: CookieOptions }[]) {
          try {
            cookiesToSet.forEach(({ name, value, options }) => cookieStore.set(name, value, options))
          } catch {
            // Called from a Server Component; the middleware refreshes the session instead.
          }
        },
      },
    }
  )
}
```

### `contractiq/lib/supabase/admin.ts`

```ts
import { createClient } from '@supabase/supabase-js'

// SERVER ONLY. Uses the service role key, which bypasses Row Level Security.
export function createAdminClient() {
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { auth: { autoRefreshToken: false, persistSession: false } }
  )
}
```

### `contractiq/lib/utils/cn.ts`

```ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

### `contractiq/types/index.ts`

```ts
export type ApiError = {
  error: { code: string; message: string }
}
```

## Step 3: Install and verify

From `contractiq/`, run in this order, and fix any error before moving on:

```bash
npm install
npx tsc --noEmit
npm run lint
npm run build
```

Then start `npm run dev` (port 3000; use 3001 if busy) and confirm `/` returns 200, `/login` returns 200 and `/dashboard` redirects to `/login`. Stop the dev server you started when done.

If `.env.local.example` was not created yet, the version above is the template; `/implementation-specs` may add more variables later.

## Step 4: Report

Print the final folder tree and the results of the four commands. Tell the user the next step is to copy `.env.local.example` to `.env.local` and fill in their Supabase and OpenAI values (never ask them to paste secrets into chat).

## Notes

- Port 3000 is the Next.js default.
- This scaffold uses the App Router (`app/`). Never create a `pages/` directory.
- The Supabase clients tolerate missing env vars at build time; only the running app needs `.env.local`.
- `pdf-parse` must be imported as `pdf-parse/lib/pdf-parse.js` in feature code, which avoids its debug-file read at import time. It is already listed in `serverComponentsExternalPackages`.
