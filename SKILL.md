---
name: design-stack
description: Orchestrates a complete web design pipeline for coding agents. Combines brand visual tokens (DESIGN.md), motion design principles, animated UI components, icon systems, and generated Lottie assets into one consistent design language. Use when building or restyling web UIs that need style plus purposeful motion and graphic assets, when a DESIGN.md lacks motion tokens, or when auditing AI-generated pages for generic looks, motion debt, or inconsistent icons.
---

# Design Stack

An **integration skill**. It ships no design assets of its own: it routes each design concern to a proven upstream open-source project and enforces one token system across all of them. All design content belongs to the upstream projects — see `references/sources.md` and `ATTRIBUTION.md`. This repo is integration only.

## The stack

| Concern | Upstream project | What you get |
|---|---|---|
| Visual style | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 133 brand DESIGN.md token files |
| Token format | [google-labs-code/design.md](https://github.com/google-labs-code/design.md) | DESIGN.md format spec, includes motion tokens |
| Motion principles | [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | timing, easing, choreography, emotional intent |
| Animated components | [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) · [magicuidesign/magicui](https://github.com/magicuidesign/magicui) | copy-paste animated React components |
| Icons | [lucide-icons/lucide](https://github.com/lucide-icons/lucide) | consistent open-source SVG icon system |
| Animation assets | [diffusionstudio/lottie](https://github.com/diffusionstudio/lottie) | text-to-Lottie asset generation |

## Setup (once per machine)

```bash
npx skills add LottieFiles/motion-design-skill   # motion principles skill
npx skills add diffusionstudio/lottie          # Lottie generation skill
npm i lucide-react                             # icons (in the target project)
```

Component libraries are copy-paste from reactbits.dev / magicui.design — no install required. Optional audit layers: `pbakaus/impeccable` (motion reviewer), `Leonxlnx/taste-skill` (art direction).

## Pipeline

Run phases in order. Concrete defaults and checklists live in `references/workflow.md`.

1. **Lock the visual style.** Use the project's DESIGN.md. If absent: pick the closest brand file from awesome-design-md, extract a reference site with dembrandt, or start from `references/design-md-template.md`. Map tokens to CSS variables / Tailwind theme before writing any UI.
2. **Complete motion tokens.** If the DESIGN.md has no `motion:` block, add one following the google-labs spec (`duration` / `delay` / `timingFunction`). Use the defaults in the template only when the brand gives no signal; otherwise derive durations and easing from the brand's character.
3. **Apply motion principles.** Follow the installed motion-design-skill: decide the job of each animation (feedback / continuity / attention / voice), author at most one focal moment per view, keep routine feedback under 200ms, respect `prefers-reduced-motion` everywhere.
4. **Select animated components.** Prefer react-bits for hero/text/background effects, magicui for marketing sections, auto-animate for list/layout transitions. Re-skin every component with the locked tokens — never ship upstream default colors, radii, or fonts.
5. **Unify icons.** One family (lucide by default), sizes 16/20/24, stroke weight matched to the brand. Decorative icons `aria-hidden="true"`; meaningful icons get a text alternative; icon-only controls get an accessible name.
6. **Generate custom animation assets.** When no component fits (loader, empty state, brand moment), use text-to-lottie to generate a Lottie JSON colored with the brand tokens; render with lottie-web or dotlottie. Keep files small; provide a static fallback.
7. **Audit.** Run the checklist in `references/workflow.md`: token consistency, reduced-motion, compositor-only properties, focus states, contrast, icon consistency, license notices.

## Hard rules

- One token system rules everything: style, motion, components, icons, and generated assets must all read from the same DESIGN.md.
- Never keep an upstream component's default palette. Re-skin first, then evaluate.
- Animate `transform` and `opacity` only; never animate layout-affecting properties on hover or scroll.
- Every animation must survive `prefers-reduced-motion: reduce` with a meaningful static or opacity-only fallback.
- One focal moment per view. Repeated section reveals are motion debt, not design.
- Do not redistribute upstream components, icons, or assets as standalone packs (react-bits is MIT + Commons Clause; see ATTRIBUTION.md). Using them inside your product is fine.
- When shipping upstream code in a product, retain its copyright/license notices as each license requires, and credit the stack in the project README.

## References

- `references/workflow.md` — phase-by-phase instructions, motion defaults, audit checklist
- `references/design-md-template.md` — DESIGN.md template with a motion token block
- `references/sources.md` — upstream catalog with licenses and roles
- `ATTRIBUTION.md` — full credits and license notes (integration-only statement)