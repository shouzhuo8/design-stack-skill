# Design Stack Skill

**One agent skill that orchestrates a complete web design stack: visual tokens + motion principles + animated components + icons + generated animation assets.**

> **Integration only.** This repository contains no upstream design assets — only original orchestration logic and links. All design content, components, icons, and animations belong to the upstream projects listed in [ATTRIBUTION.md](ATTRIBUTION.md). Not affiliated with or endorsed by any upstream project.

[中文说明](README.zh-CN.md) · [Live landing page](https://shouzhuo8.github.io/design-stack-skill/)

## Preview

![Design Stack landing page](assets/hero.png)

### Motion demos

**Hero — five-layer stack assembly, particle constellation, gradient shine:**

![Hero animation](assets/demo-hero.gif)

**Live token engine — one UI re-skinned across five real brand token sets; colors, radii and motion personality switch together:**

![Theme engine animation](assets/demo-themes.gif)

## Why

`DESIGN.md` collections (like awesome-design-md) give coding agents excellent **static** visual tokens — colors, type, spacing, components — but most instances ship **no motion and no graphic assets**. Meanwhile the motion and asset ecosystem lives in separate projects. This skill is the glue: it tells the agent which upstream project owns which concern, and forces everything through one token system so the result looks designed, not assembled.

## The stack

| Layer | Project | License |
|---|---|---|
| Visual tokens | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | MIT |
| Token format spec (incl. motion tokens) | [google-labs-code/design.md](https://github.com/google-labs-code/design.md) | Apache-2.0 |
| Motion principles | [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | MIT |
| Animated components | [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) · [magicuidesign/magicui](https://github.com/magicuidesign/magicui) | MIT + Commons Clause · MIT |
| Icons | [lucide-icons/lucide](https://github.com/lucide-icons/lucide) | ISC (Feather-derived icons MIT) |
| Animation assets | [diffusionstudio/lottie](https://github.com/diffusionstudio/lottie) | MIT |

Optional layers: [impeccable](https://github.com/pbakaus/impeccable) (motion review), [taste-skill](https://github.com/Leonxlnx/taste-skill) (art direction), [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (design intelligence data), [dembrandt](https://github.com/dembrandt/dembrandt) (extract any site's design system). Full catalog: [references/sources.md](references/sources.md).

## Install

```bash
npx skills add shouzhuo8/design-stack-skill
```

Works with Claude Code, Cursor, Codex, GitHub Copilot and [40+ agents](https://skills.sh). Manual install: copy this folder into your agent's skills directory (e.g. `.claude/skills/design-stack/`).

Recommended companions (the skill will remind you):

```bash
npx skills add LottieFiles/motion-design-skill
npx skills add diffusionstudio/lottie
```

## Usage

Example prompts:

- "Use design-stack: build a landing page for a dev tool in Linear's visual style, with one focal hero animation and consistent lucide icons."
- "Restyle this dashboard to match our DESIGN.md. Add motion tokens where missing, then audit reduced-motion support."
- "Generate a Lottie loader that matches our brand tokens and wire it into the empty state."

The skill runs a 7-phase pipeline: lock style → complete motion tokens → apply motion principles → select animated components → unify icons → generate custom assets → audit. Details in [references/workflow.md](references/workflow.md).

## What's inside

```
SKILL.md                        # the skill: pipeline + hard rules
references/workflow.md          # phase-by-phase defaults & audit checklist
references/design-md-template.md# DESIGN.md template with motion tokens
references/sources.md           # upstream catalog (licenses, roles)
ATTRIBUTION.md                  # full credits + license notes
LICENSE                         # MIT — covers our original content only
docs/index.html                 # landing page (served via GitHub Pages)
assets/                         # README previews: static PNG + animated GIFs
```

## License

MIT for the original orchestration content in this repo. Upstream projects keep their own licenses — read [ATTRIBUTION.md](ATTRIBUTION.md) before redistributing anything. Note in particular: react-bits is **MIT + Commons Clause** (use in your products freely; do not resell/redistribute the components themselves).