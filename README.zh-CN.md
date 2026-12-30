# Design Stack Skill（设计全栈技能）

**一个 Agent Skill，把网页设计的完整链路编排起来：视觉令牌 + 动效原则 + 动画组件 + 图标系统 + 生成式动画资产。**

> **仅作整合。** 本仓库不包含任何上游设计资产，只有原创的编排逻辑与链接。所有设计内容、组件、图标、动画均归属 [ATTRIBUTION.md](ATTRIBUTION.md) 中列出的上游项目。与任何上游项目无附属或背书关系。

[English](README.md) · [在线落地页](https://shouzhuo8.github.io/design-stack-skill/)

## 预览

![Design Stack 落地页](assets/hero.png)

### 动态演示

**首屏——五层栈装配、粒子星群、渐变流光：**

![首屏动画](assets/demo-hero.gif)

**实时令牌引擎——同一套 UI 在五个真实品牌令牌间换肤；颜色、圆角与动效性格一起切换：**

![换肤引擎动画](assets/demo-themes.gif)

## 为什么做这个

DESIGN.md 合集（如 awesome-design-md）给编码 Agent 提供了优秀的**静态**视觉令牌——颜色、字体、间距、组件——但大多数实例**没有动效、没有图形资产**。而动效与资产生态分散在别的项目里。这个技能就是胶水：告诉 Agent 每个设计环节该用哪个上游项目，并强制所有产出走同一套令牌系统，让结果看起来是「设计出来的」，而不是「拼出来的」。

## 技术栈

| 层 | 项目 | 许可证 |
|---|---|---|
| 视觉令牌 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | MIT |
| 令牌格式规范（含 motion 令牌） | [google-labs-code/design.md](https://github.com/google-labs-code/design.md) | Apache-2.0 |
| 动效原则 | [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | MIT |
| 动画组件 | [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) · [magicuidesign/magicui](https://github.com/magicuidesign/magicui) | MIT + Commons Clause · MIT |
| 图标 | [lucide-icons/lucide](https://github.com/lucide-icons/lucide) | ISC（Feather 衍生图标为 MIT） |
| 动画资产 | [diffusionstudio/lottie](https://github.com/diffusionstudio/lottie) | MIT |

可选增强层：[impeccable](https://github.com/pbakaus/impeccable)（动效审查）、[taste-skill](https://github.com/Leonxlnx/taste-skill)（美术指导）、[ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)（设计智能数据）、[dembrandt](https://github.com/dembrandt/dembrandt)（一条命令提取网站设计系统）。完整目录见 [references/sources.md](references/sources.md)。

## 安装

```bash
npx skills add shouzhuo8/design-stack-skill
```

支持 Claude Code、Cursor、Codex、GitHub Copilot 等 [40+ 宿主](https://skills.sh)。手动安装：把本目录复制到宿主的技能目录（如 `.claude/skills/design-stack/`）。

建议配套安装（技能运行时也会提醒）：

```bash
npx skills add LottieFiles/motion-design-skill
npx skills add diffusionstudio/lottie
```

## 用法

示例提示词：

- 「用 design-stack：按 Linear 的视觉风格做一个开发者工具落地页，一个焦点级 hero 动画，图标统一用 lucide。」
- 「把这个仪表盘重构成我们 DESIGN.md 的风格，补齐缺失的 motion 令牌，然后审查 reduced-motion 支持。」
- 「生成一个符合品牌令牌的 Lottie 加载动画，接到空状态页上。」

技能按 7 阶段流水线执行：锁定风格 → 补齐动效令牌 → 应用动效原则 → 选择动画组件 → 统一图标 → 生成定制资产 → 审查。细节见 [references/workflow.md](references/workflow.md)。

## 目录结构

```
SKILL.md                        # 技能本体：流水线 + 硬性规则
references/workflow.md          # 分阶段默认值与审查清单
references/design-md-template.md# 含 motion 令牌的 DESIGN.md 模板
references/sources.md           # 上游目录（许可证、分工）
ATTRIBUTION.md                  # 完整出处 + 许可说明
LICENSE                         # MIT —— 仅覆盖本仓库原创内容
docs/index.html                 # 落地页（GitHub Pages 在线访问）
assets/                         # README 预览：静态 PNG + 动态 GIF
```

## 许可证

本仓库原创编排内容为 MIT。上游项目各自保留原许可证——转载/再分发前请阅读 [ATTRIBUTION.md](ATTRIBUTION.md)。特别注意：react-bits 为 **MIT + Commons Clause**（可自由用于自己的产品，但不得单独转售/再分发组件本身）。