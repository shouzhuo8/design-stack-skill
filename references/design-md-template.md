# DESIGN.md template (with motion tokens)

An original template written for this skill. It follows the token-plus-rationale format of the [google-labs-code/design.md specification](https://github.com/google-labs-code/design.md) (Apache-2.0), including its `motion` token type (`duration` / `delay` / `timingFunction`). Replace every value with the brand's real tokens; the values below are neutral placeholders, not a design recommendation.

```md
---
name: <Brand or product name>
colors:
  primary: "#1A1C1E"
  secondary: "#6C7278"
  accent: "#B8422E"
  canvas: "#F7F5F2"
  surface: "#FFFFFF"
  ink: "#1A1C1E"
  muted: "#6C7278"
  border: "#E4E1DC"
typography:
  h1: { fontFamily: <Display family>, fontSize: 3rem, fontWeight: 600, lineHeight: 1.1 }
  h2: { fontFamily: <Display family>, fontSize: 2rem, fontWeight: 600, lineHeight: 1.2 }
  body-md: { fontFamily: <Text family>, fontSize: 1rem, fontWeight: 400, lineHeight: 1.6 }
  label-caps: { fontFamily: <Text family>, fontSize: 0.75rem, fontWeight: 500, letterSpacing: 0.08em }
rounded:
  sm: 4px
  md: 8px
  lg: 12px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
motion:
  feedback: { duration: 150ms, timingFunction: cubic-bezier(0.2, 0, 0, 1) }
  entrance: { duration: 300ms, timingFunction: cubic-bezier(0.16, 1, 0.3, 1) }
  exit: { duration: 200ms, timingFunction: cubic-bezier(0.4, 0, 1, 1) }
  stagger: { delay: 40ms }
  focal: { duration: 900ms, timingFunction: cubic-bezier(0.16, 1, 0.3, 1) }
---

## Overview

<One paragraph: the visual world in plain language. What does this product feel like, and why?>

## Colors

<What each color is for, where it may appear, and contrast rules. Name forbidden combinations.>

## Typography

<Family roles, hierarchy rules, line-length limits, what never to do (e.g. no italic body).>

## Layout & Spacing

<Grid, max widths, density philosophy, whitespace rules, responsive breakpoints.>

## Depth & Surfaces

<Shadow scale, elevation meaning, border vs shadow policy, dark-mode surface mapping.>

## Shapes

<Rounded scale usage: which radius for cards, buttons, inputs, media.>

## Motion & Micro-interactions

<The motion thesis: personality (precise / playful / editorial), the one focal moment this
product earns, feedback rules, stagger rules, and the reduced-motion fallback policy.
Reference the motion tokens above; do not introduce orphan durations.>

## Components

<Button / card / input / nav styles with static states (hover, pressed, focus, disabled)
expressed as token changes, not new hard-coded values.>

## Do / Don't

- Do: <brand-specific guardrails>
- Don't: <generic AI-slop patterns to avoid: purple gradients, glassmorphism everywhere,
  repeated scroll reveals, emoji as icons, mixed icon families>

## Known Gaps

<What this file does not capture: animation choreography beyond tokens, illustration
assets, photography direction, sound. Point to the upstream projects that cover them.>
```

## Notes

- Keep tokens machine-readable (YAML) and rationale human-readable (prose) — that pairing is the core of the format.
- If you extract a brand from [awesome-design-md](https://github.com/VoltAgent/awesome-design-md), its files usually lack the `motion:` block; add one here and mark it in Known Gaps as authored by you, not extracted.
- Motion token defaults and budgets: see `references/workflow.md` (this skill's own recommendations).