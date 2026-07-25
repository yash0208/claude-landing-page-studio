<div align="center">

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│        ██╗      █████╗ ███╗   ██╗██████╗ ██╗███╗   ██╗ ██████╗    │
│        ██║     ██╔══██╗████╗  ██║██╔══██╗██║████╗  ██║██╔════╝    │
│        ██║     ███████║██╔██╗ ██║██║  ██║██║██╔██╗ ██║██║  ███╗   │
│        ██║     ██╔══██║██║╚██╗██║██║  ██║██║██║╚██╗██║██║   ██║   │
│        ███████╗██║  ██║██║ ╚████║██████╔╝██║██║ ╚████║╚██████╔╝   │
│        ╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝╚═════╝ ╚═╝╚═╝  ╚═══╝ ╚═════╝   │
│                                                                     │
│              PAGE  ·  STUDIO  ·  for  Claude  Code                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

# Claude Landing Page Studio

**The Claude Code skill that builds landing pages like a senior CRO team — not a template generator.**

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg?style=flat-square)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-orange?style=flat-square)](https://claude.ai/code)
[![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square)](package.json)
[![Next.js](https://img.shields.io/badge/Next.js-ready-black?style=flat-square&logo=next.js)](https://nextjs.org)
[![Astro](https://img.shields.io/badge/Astro-ready-orange?style=flat-square&logo=astro)](https://astro.build)

[Install](#installation) · [Usage](#usage) · [How it works](#how-it-works) · [Modes](#modes) · [Visual Assets](#visual-assets)

</div>

---

## The Problem With Every Other Landing Page Tool

Most tools give you a template. You fill in your copy, swap the colors, and ship something that looks like every other SaaS landing page on the internet.

**This skill is different.** It reads your codebase, researches your market, studies your competitors, and builds a page engineered around your specific audience, traffic source, and conversion goal — inside your existing stack, without touching what it shouldn't.

---

## What It Does

```
Your repo  →  Scan  →  Interview  →  Research  →  3 Hook Concepts
    ↓
3 Design Directions  →  Visual Assets  →  Full Implementation
    ↓
SEO  →  Accessibility  →  Core Web Vitals  →  Evidence-based Report
```

- **Scans your codebase first** — framework, components, design tokens, existing SEO setup, analytics
- **Asks one compact interview** — only for what it can't infer
- **Researches your market** — search intent, competitors, customer language, underserved angles
- **Generates 3 genuinely different hook concepts** — not superficial rewrites of the same headline
- **Presents 3 design directions** — grounded in your product, not from a template library
- **Plans visual assets with full rights tracking** — existing, stock, or Higgsfield-generated
- **Implements complete SEO** — structured data, Core Web Vitals, Open Graph, canonical URLs
- **Optionally creates a blog/content cluster** — to support organic search without weakening conversion
- **Produces an evidence-based report** — pass / pass with risks / fail, tied to actual measurements

---

## Installation

```bash
# Via skills CLI
npx skills add yash0208/claude-landing-page-studio

# Manual
mkdir -p ~/.claude/skills/landing-page-master
curl -o ~/.claude/skills/landing-page-master/SKILL.md \
  https://raw.githubusercontent.com/yash0208/claude-landing-page-studio/main/skills/landing-page-master/SKILL.md
```

---

## Usage

Run from inside any web project:

```bash
# Full build — scan → interview → strategy → build → QA → report
/landing-page-master build

# Redesign an existing page (preserves your stack)
/landing-page-master redesign

# Audit only — reads everything, edits nothing
/landing-page-master audit

# Market + competitor research only
/landing-page-master research

# Evidence-based landing page report
/landing-page-master report

# Blog/content cluster planning
/landing-page-master blog-plan

# Visual asset planning + sourcing
/landing-page-master assets

# Build with supporting blog cluster
/landing-page-master build --with-blog

# Build with visual asset production
/landing-page-master build --with-assets

# Full production run
/landing-page-master build --with-blog --with-assets
```

---

## How It Works

### 18-Phase Workflow

| Phase | What happens |
|-------|-------------|
| 0 | Interpret mode, scope, and approvals |
| 1 | Silent codebase scan — no questions yet |
| 2 | Choose page mode (paid, organic hybrid, product route) |
| 3 | One compact interview for true unknowns only |
| 4 | Market, search intent, and competitor research |
| 5 | Conversion brief + 3 genuinely different hook concepts |
| 6 | 3 design directions with full design system spec |
| 6A | Visual asset plan + rights tracking |
| 7 | Page architecture — every section earns its place |
| 8 | Conversion copy written from desired action backward |
| 9 | Library selection (reuse existing before adding new) |
| 10 | MCP and tooling setup |
| 11 | Full implementation — no TODOs, no half-finished mobile |
| 12 | Technical SEO implementation |
| 13 | Claude SEO adapter (delegates to plugin if installed) |
| 14 | Blog/content cluster *(--with-blog)* |
| 15 | Matching email *(explicit request only)* |
| 16 | Analytics event map + experiment hypotheses |
| 17 | QA at 375px / 768px / 1440px + CWV checks |
| 18 | Evidence-based landing page report |

---

## Modes

| Mode | Description |
|------|-------------|
| `build` | Full end-to-end build |
| `redesign` | Redesign existing page, preserve stack |
| `audit` | Read-only analysis, no code edits |
| `report` | Evidence-based report only |
| `research` | Market + competitor research only |
| `blog-plan` | Keyword cluster and article briefs |
| `assets` | Visual asset planning and sourcing |
| `asset-audit` | Audit existing asset rights and performance |

---

## Supported Stacks

Works in any web framework:

```
Next.js  ·  Astro  ·  Remix  ·  SvelteKit  ·  Nuxt  ·  Plain HTML/CSS/JS
```

---

## Visual Assets

The skill uses a strict source-priority order — it won't jump to AI generation when real assets exist:

```
1. Existing rights-cleared brand/product assets
2. Real product captures (screenshots, diagrams, recordings)
3. Original SVG/CSS/illustration in your codebase
4. Rights-reviewed stock (Pexels, Unsplash, Pixabay, Openverse)
5. Higgsfield-generated imagery/video (opt-in, approval required)
6. Type-led layout with no external image
```

Every production asset gets a manifest entry with source, license, rights status, alt/caption decision, and optimized derivatives.

### Higgsfield (opt-in)

```bash
npm i -g @higgsfield/cli
higgsfield auth login
npx skills add higgsfield-ai/skills
```

The skill will **never** call Higgsfield without first showing you a production summary — assets to generate, reference uploads, privacy implications, estimated credit usage — and requiring your explicit approval.

### Stock Media

```bash
export PEXELS_API_KEY=your_key
export UNSPLASH_ACCESS_KEY=your_key
export PIXABAY_API_KEY=your_key
```

Keys stay local. Never committed.

---

## Design Stack

Use **one primary art director** per run:

| Art Director | Best For |
|---|---|
| **Hallmark** | Highly distinctive marketing, anti-template structure |
| **Impeccable** | Product/design context, live iteration, existing codebase |
| **Anthropic Frontend Design** | Lighter baseline |

Add specialist passes on top: Emil's skills for motion polish, shadcn for component foundation, Taste for reference-board critique. Never activate all design skills at once.

---

## Optional MCP Setup

```json
{
  "mcpServers": {
    "shadcn": { "command": "npx", "args": ["shadcn@latest", "mcp"] },
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--isolated", "--no-usage-statistics"]
    }
  }
}
```

---

## Generated Files

```
.landing-page-studio/
  strategy/
    PROJECT_SCAN.md          ← codebase profile
    RESEARCH.md              ← market + competitor research
    LANDING_PAGE_BRIEF.md    ← conversion strategy + 3 hook concepts
    DESIGN.md                ← full design system spec
    PAGE_ARCHITECTURE.md     ← section-by-section plan
    COPY_DECK.md             ← complete copy
    SEO.md                   ← SEO implementation notes
    EXPERIMENT_PLAN.md       ← A/B test hypotheses
  reports/
    2025-01-01-landing-page-report.md
    2025-01-01-landing-page-report.json
  assets/
    source/                  ← original unmodified assets
    stock/                   ← downloaded stock media
    generated/               ← Higgsfield outputs
    optimized/               ← delivery-ready derivatives
    manifests/               ← asset-manifest.json
    storyboards/             ← SHOT_LIST.md, STORYBOARD.md
```

Add `source/` and `generated/` folders to `.gitignore` — the skill reminds you.

---

## What It Won't Do

- Generate generic templates disconnected from your product
- Fabricate testimonials, logos, stats, or social proof
- Spend credits or call paid providers without your approval
- Clone competitor copy, designs, or premium templates
- Edit application code during `audit` or `report` runs
- Claim an external SEO audit ran when it didn't

---

## License

MIT — built by [yash0208](https://github.com/yash0208)
