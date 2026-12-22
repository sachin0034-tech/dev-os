---
name: design-system
description: >
  Enforces the project's design system on every UI component, page, and style
  decision. Always apply this skill when writing any frontend code — components,
  layouts, pages, CSS, Tailwind classes, or inline styles. Trigger when the user
  asks to build a page, component, UI, screen, layout, or anything visual. Also
  trigger when the user says "make it look like the design", "follow the design
  system", "use our colors", or "style this properly". Never use arbitrary
  colors, spacing, or typography that are not defined in the design system.
---

## Design System Source of Truth

All design tokens, colors, typography, spacing, components, and rules live in:

**`docs/design.md`**

Before writing any UI code, **read `docs/design.md` in full**, then read `contractiq/tailwind.config.ts`, which already maps these tokens to Tailwind classes. Every decision — colors, spacing, fonts, component styles, layout — must come from that file.

If `docs/design.md` does not exist yet, create it by asking the user the following questions with `AskUserQuestion`, then write the file:

1. What is the product name and visual personality? (e.g. "enterprise SaaS", "consumer app", "developer tool")
2. What are the primary brand colors? (provide hex values if known, or describe the mood)
3. What fonts should be used? (or should we default to Inter for UI and JetBrains Mono for code?)
4. Are there any existing designs, Figma files, or brand guidelines to reference?

Once you have the answers, generate `docs/design.md` with the full design system — including color tokens (brand, semantic, surface, text), typography scale, spacing scale, layout zones, component specs (buttons, cards, inputs, tables), icon library, motion, and accessibility rules.

---

## How the tokens are used in code

`contractiq/tailwind.config.ts` and `contractiq/app/globals.css` implement `docs/design.md`. Use only these classes:

- Surfaces: `bg-surface-page`, `bg-surface-card`, `bg-surface-subtle`
- Text: `text-content-primary`, `text-content-secondary`, `text-content-disabled`, `text-content-inverse`
- Borders: `border-line`, `border-line-strong`
- Brand and state: `bg-brand` / `hover:bg-brand-hover` / `bg-brand-subtle`, `success`, `danger`, `warning`, `accent` (each with `-subtle` tint)
- Type scale: `text-h1` ... `text-h5`, `text-body-lg` (16/24 medium), `text-body-sm` (12/18 regular)
- Radius: `rounded-card` (8), `rounded-button` (6), `rounded-input` (6), `rounded-badge` (4), `rounded-modal` (12)
- Motion: `duration-fast` (150ms), `duration-panel` (250ms)
- Font: Inter (loaded in `app/layout.tsx` as `--font-inter`), the only typeface
- Icons: `lucide-react`

If a needed token is missing, add it to `tailwind.config.ts` from `docs/design.md`; never use arbitrary values like `bg-[#123456]` or `p-[13px]`.

## Rules (always apply, regardless of project)

1. Never use colors, spacing, or fonts not defined in `docs/design.md`
2. Never hardcode hex values — always reference the named token
3. Always use the component specs from `docs/design.md` for buttons, cards, forms, and tables
4. Always use the icon library and size specified in `docs/design.md`
5. Always keep transitions at the duration and easing defined in `docs/design.md`
6. WCAG AA compliance minimum — maintain 4.5:1 text contrast ratio
7. Keyboard navigation and visible focus states on all interactive elements
