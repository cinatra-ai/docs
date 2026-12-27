# Working with the design skill

This page is how Claude, Cursor, and any other agent applies the Cinatra design system to real code: what it enforces, how the validation harness works, and where the binding rules live.

---

## Operational sources (in order)

When an agent or human is making a styling decision, they consult:

The **non-negotiables** below (resolutions D1/D2 + R1–R4) and the token map (semantic role → CSS var → Tailwind utility) — the binding, code-side rules, enforced by the scanners in [Validation harness](#validation-harness).

The HTML spec ([`design-system.html`](./design-system.html)) is the **normative reference**; the non-negotiables below record the owner deviations and implementation resolutions applied on top of it, and defer to it on anything they don't cover.

---

## Non-negotiables

These rules are gating. The scanners enforce them; CI fails when they're violated.

1. **No UI removal.** Never delete or restyle-by-guess a UI element because it does not fit the spec. Record an uncovered-UI decision first — see [When to add a register row](#when-to-add-a-register-row).
2. **Running = indigo** (R1). Red is destructive-only.
3. **No colors outside tokens.** Every color in `src/**` must be a semantic token (`bg-primary`, `text-foreground`, `border-line`, etc.) or an allowlisted exception in `scripts/design/allowlist-raw-colors.json`. Raw hex codes in `.tsx`/`.ts`/`.css` outside the allowlist will fail `pnpm design:scan:raw`.
4. **JetBrains Mono for microcopy / IDs / table headers** (R4 + spec §IX 3). Use `font-mono`.
5. **Inter body deviation** (D1). Do NOT introduce Archivo as body text. Use `font-display` for headlines, drop-caps, and italic 800 numerics only.
6. **Dark must-not-regress** (D2). Do NOT add hand-rolled `dark:` overrides on primitives; the semantic token palette already adapts. If a primitive needs different visual handling in dark mode, add a register row.
7. **Status semantics flow through `StatusPill`.** Never hand-roll a status pill with raw color classes (`bg-emerald-50` + `text-emerald-700` etc.). Use `<StatusPill status="approved">` and let the central adapter (`src/lib/status-adapter.ts`) map your domain enum.

---

## Validation harness

Four gates run on every commit (or every `pnpm design:scan` invocation):

| Gate | Command | What it does |
|---|---|---|
| Raw-color scanner | `pnpm design:scan:raw` | Fails on any unallowlisted hex / oklch / rgba / banned Tailwind palette utility in `src/**`. Allowlist at `scripts/design/allowlist-raw-colors.json`. |
| Status-render scanner | `pnpm design:scan:status` | Fails when any site outside `src/lib/status-adapter.ts` or `src/components/ui/status-pill.tsx` hand-rolls a status pill with raw color classes for the canonical status words. |
| Chart-color scanner | `pnpm design:scan:charts` | Surfaces hard-coded recharts series colors. Non-gating; the register owns the policy. |
| Token snapshot | `pnpm design:tokens:check` | Fails when the `:root` / `.cinatra` / `.dark` / `@theme inline` token surface drifts from the committed baseline snapshot. |

All four ride on `pnpm typecheck` as the deltaless gate.

Aggregated: `pnpm design:scan` runs raw + status + charts in sequence.

To intentionally change tokens (e.g. owner-approved palette tweak), update the source CSS and run `pnpm design:tokens:write` to refresh the baseline, then commit the new snapshot alongside the CSS change.

---

## When to add a register row

If you're about to style a UI element that the spec does not cover (e.g. a Cinatra-specific visualization, a niche admin widget, a third-party component wrapper), record the decision — the surface (file path), the issue, and one of the taxonomy codes below — in the pull request description before writing the styling:

- `ADOPT_NEAREST_RULE` — spec doesn't name this element, but the nearest spec rule applies cleanly.
- `KEEP_LEGACY_FOR_NOW` — element is functioning, doesn't match spec, untouched.
- `EXTERNAL_COMPONENT_BOUNDARY` — third-party component, cinatra doesn't control chrome.
- `DEPRECATED_BUT_NOT_REMOVED` — on path to deprecation, still wired.
- `NEEDS_OWNER_DECISION` — conflict requires owner input. Frozen.
- `NEEDS_SPEC_EXTENSION` — spec is silent on a load-bearing element. Frozen.

Only then write the styling. A change that lacks this record is expected to be caught and reverted at code review.

---

## Composition with the shadcn skill

Design and shadcn/ui concerns compose but do not overlap:

- **Design** owns *what color* and *what semantic*. The non-negotiables above, the token map, the register procedure, and the validation harness.
- **shadcn/ui** owns *how to compose* and *how to add*. The component CLI (`pnpm dlx shadcn@4.8.2 add <component>`), the registry conventions, the variant CVA shape.

When a primitive needs token-only changes, consult this page. When a primitive needs API changes or a new variant, consult the shadcn/ui component docs. Most primitive work touches both.

---

## When the spec drifts

When the spec (`design-system.html`) is updated, rerun the harness. The non-negotiables above record the owner deviations and resolutions applied on top of the spec; if a spec change appears to conflict with a recorded resolution, stop and request owner reconciliation.

---

## `.liner-notes` utility

For prose surfaces that match spec §IX 5 (run summary, campaign retrospective, post-mortem write-up), wrap the prose in a `<div className="liner-notes">`. The utility provides:

- 2-column flow with a navy hairline column rule (collapses to 1 column under 480px).
- Burgundy italic-800 drop-cap on the first paragraph's first letter (Archivo, `var(--cinatra-red)`).
- JetBrains Mono small-caps on the first paragraph's first line.

The utility is opt-in — never auto-apply to a body region. The fixture row at `/design-fixtures` shows the rendered output as a visual reference. The uncovered UI register records the adoption rationale.

## Design reconciliation updates

The design system includes tokens, primitives, scanners, and the design fixtures page. The deployed implementation has been reconciled with the spec for four call-site surfaces:

### New token — `--brand-mustard`

The dedicated `--brand-mustard` token lives in `packages/design/src/tokens.css` and is bound through `@theme inline` as `--color-brand-mustard`. Its value depends on the theme pack: the default `neutral` pack sets it to `var(--foreground)`, and the `retro` pack sets it to `#9c7434`. Use `text-brand-mustard` / `bg-brand-mustard` / `border-brand-mustard` for page-title display. **Always go through `<PageHeader tone="mustard">` — never inline `text-brand-mustard` on a raw h1.** The token is deliberately separate from `--warning` (the same value in the light mode of the `retro` pack, but decoupled) so page-title brand chrome cannot hijack status semantics.

The global `.cinatra h1` font-family rule does not own PageHeader typography; PageHeader's h1 className owns page-title typography end-to-end.

### PageHeader — three new props

`<PageHeader>` (`src/components/page-header.tsx`) gains:

- `size?: "sm" | "md" | "lg"` (default `"lg"` = 28px). `"md"` = 24px for action-heavy admin/settings/detail subpages with long titles; `"sm"` = 20px for nested sub-screens.
- `tone?: "ink" | "mustard"` (default `"ink"` = `text-foreground`). `"mustard"` = `text-brand-mustard`, opt-in per route for brand-y top-level pages; in the default `neutral` pack it has the same color as the page text.
- `divider?: boolean` (default `true`). When `true`, renders `<PageHeaderRule />` beneath the header block — a tiny `"use client"` wrapper around `<Separator major decorative />` so PageHeader itself stays a server component.

The root element is `<header>` for cleaner semantics. The h1 className is `font-display italic font-extrabold text-balance` + per-size `text-page-title-sm` / `text-page-title-md` / `text-page-title-lg` (20px / 24px / 28px) + per-tone `text-foreground` / `text-brand-mustard`.

Default for every route today is `size="lg"` + `tone="ink"`; opting routes into mustard or md requires design review.

### PageHeaderRule — server/client split

`src/components/page-header-rule.tsx` is a tiny `"use client"` file rendering `<Separator major decorative />`. PageHeader imports it and renders conditionally on `divider`. Inlining the Separator into PageHeader itself would force the `"use client"` directive onto PageHeader, which would drag every PageHeader call site (~70 imports across `src/app/`) onto a client boundary unnecessarily.

### BrandMark — the logo lockup

`src/components/brand-mark.tsx` draws the horizontal lockup, the mark and the outlined "Cinatra" wordmark, as one `<svg>`. The geometry comes from `packages/design/src/brand/logo.ts`, which `src/lib/cinatra-brand.ts` re-exports.

- The logo is ink only: mark and wordmark fill with `currentColor`. No theme and no mode gives it a brand color.
- `tone` is `"ink"` (default, `text-foreground`) or `"paper"` (`text-background`).
- `size` (default 28) is the wordmark font-size equivalent in CSS px.
- The static icons (`src/app/icon.svg`, `src/app/apple-icon.png`) do not import the geometry. When it changes, update them by hand.

### Brand colors for embed bundles

`packages/design/src/brand/colors.ts` holds the brand theme colors for embed bundles and third-party widgets. Its values come from `packages/design/src/tokens.css`; do not edit the file by hand. Its `.cinatra` theme values include `accent #364e81`, `accentHover #2d416c`, and `line #15213a14`. `wordmarkColor` is the light `--foreground` of the default `neutral` pack. `logoColor` is burgundy `#7a2e3a`, for the `.cinatra` themed mode only.

### Editorial-boundary register row (HISTORICAL)

The blog draft editor `EDITORIAL_COMPONENT_BOUNDARY` carve-out is
retired — the legacy editor file (`src/lib/blog/draft-editor.tsx`) was
deleted with the rest of the `/assets/asset-blog/*` route tree. The
replacement editing surface (the `artifact-edit-text` portlet on the
blog-content-workflow extension's dashboard) renders inside the standard
`<PageHeader>`-owned chrome, so the scanner no longer needs the
carve-out. Future drift detection still focuses on second h1s or a
spec-extension for content-preview h1 rules.
