# Workflow — phase-by-phase

Original orchestration content of this skill. Upstream projects are linked, never vendored. Defaults below are **this skill's own recommendations**, not upstream specifications; override them whenever the brand's DESIGN.md says otherwise.

## Phase 1 — Lock the visual style

1. Look for `DESIGN.md` in the project root (or `design/`, `.claude/`, docs).
2. If absent, choose one source:
   - Closest brand match from [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (`design-md/<brand>/DESIGN.md`).
   - Extract a reference site: [dembrandt](https://github.com/dembrandt/dembrandt) produces DESIGN.md + tokens + Tailwind/shadcn output in one command.
   - Start from `references/design-md-template.md` and fill it with the user.
3. Map tokens to the codebase **before** writing UI: CSS custom properties (`--color-*`, `--radius-*`, `--space-*`, `--motion-*`) or Tailwind theme extension. Every later phase reads from this mapping, never from hard-coded values.

## Phase 2 — Complete motion tokens

The [google-labs design.md spec](https://github.com/google-labs-code/design.md) defines a `motion:` token type: an object with `duration`, `delay`, `timingFunction`. Many brand DESIGN.md files omit it (static extraction cannot capture timing). Add it:

```yaml
motion:
  feedback:  { duration: 150ms, timingFunction: cubic-bezier(0.2, 0, 0, 1) }
  entrance:  { duration: 300ms, timingFunction: cubic-bezier(0.16, 1, 0.3, 1) }
  exit:      { duration: 200ms, timingFunction: cubic-bezier(0.4, 0, 1, 1) }
  stagger:   { delay: 40ms }
  focal:     { duration: 900ms, timingFunction: cubic-bezier(0.16, 1, 0.3, 1) }
```

Default budget (override per brand):

| Job | Duration | Notes |
|---|---|---|
| Hover / press feedback | 100–200ms | transform/opacity only |
| State change (toggle, tab) | 150–250ms | explain the change, don't decorate |
| Entrance / reveal | 250–400ms | stagger 30–60ms, max ~6 items |
| Page / route transition | ≤400ms | never block interaction |
| One focal moment | ≤1.2s | authored, once per view, skippable |

## Phase 3 — Apply motion principles

Defer to the installed [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) for philosophy (timing, easing, choreography, emotional intent, Disney principles). This skill adds the orchestration constraints:

- Write a one-paragraph **motion thesis** before implementing: focal moment, continuity needs, feedback needs, performance budget. (Method credit: [impeccable](https://github.com/pbakaus/impeccable)'s animate reference.)
- Match motion personality to the brand: precise brands get short eased transitions; playful brands may use springs; editorial brands get almost none.
- `prefers-reduced-motion: reduce` → replace movement with opacity-only ≤150ms or the final state immediately. Non-negotiable.

## Phase 4 — Select animated components

| Need | First choice | Alternative |
|---|---|---|
| Hero / text effects / backgrounds | [react-bits](https://reactbits.dev) | magicui |
| Marketing sections (marquee, beam, ticker…) | [magicui](https://magicui.design) | react-bits |
| List / layout add-remove-move | [auto-animate](https://github.com/formkit/auto-animate) | [motion](https://github.com/motiondivision/motion) layout |
| General animation runtime | [motion](https://motion.dev) | CSS transitions |

Rules:
- Copy the component into the project, then **re-skin with Phase 1 tokens**: colors, radii, fonts, shadows. Upstream defaults are demos, not design.
- Prefer CSS/compositor-friendly implementations; lazy-load heavy canvas/WebGL effects; cap particle counts.
- react-bits is MIT + Commons Clause: using components inside your product is allowed; redistributing the components themselves (alone, bundled, or ported) is not. Never vendor them into a component pack for sale.

## Phase 5 — Unify icons

- One family: [lucide](https://lucide.dev) by default (`npm i lucide-react`); heroicons or Phosphor if the brand DESIGN.md names them.
- Sizes 16 / 20 / 24 only; stroke weight consistent (1.5–2), matched to the brand's type weight.
- Accessibility: decorative → `aria-hidden="true"`; meaningful without visible text → text alternative; inside a control → the control gets an accessible name and state (`aria-pressed`, `aria-expanded`).
- Do not mix icon families in one surface. (Catalog credit: ui-ux-pro-max's icons.csv conventions.)

## Phase 6 — Generate custom animation assets

When no component fits (loader, empty state, brand moment):

1. Use [diffusionstudio/lottie](https://github.com/diffusionstudio/lottie) (text-to-lottie) with the coding agent; feed it the brand colors and the motion thesis.
2. Export Lottie JSON / dotLottie; render with [lottie-web](https://github.com/airbnb/lottie-web) or a dotlottie player.
3. Keep files small (target <100KB), loop only where semantically right, and ship a static fallback for reduced-motion and load failure.
4. For exported MP4/GIF/WebM needs, motion-design-skill's README documents the LottieFiles Creator MCP path.

## Phase 7 — Audit checklist

- [ ] All colors/radii/fonts trace to DESIGN.md tokens (grep for stray hex values).
- [ ] Motion tokens present and used; no orphan durations/easings.
- [ ] `prefers-reduced-motion` honored everywhere (test with emulation).
- [ ] Only `transform`/`opacity` animated on hover/scroll; no layout thrash.
- [ ] One focal moment per view; routine feedback ≤200ms.
- [ ] Focus-visible states, contrast, keyboard paths intact after restyle.
- [ ] One icon family, consistent sizes/strokes, correct ARIA.
- [ ] Lottie assets have static fallbacks; bundle impact measured.
- [ ] Upstream license notices retained where code was copied; stack credited in project README.
- [ ] Optional: run impeccable's motion-reviewer / critique for a second pass.