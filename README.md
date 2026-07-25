# claude-landing-page-studio

A Claude Code skill for building conversion-focused, SEO-ready landing pages for any business or tool.

## What it does

- Scans your existing codebase before touching anything
- Asks one compact interview for only what it can't infer
- Researches market, search intent, competitors, and customer language
- Generates three genuinely different conversion hook concepts
- Presents three design directions grounded in your product's world
- Builds or redesigns a complete, accessible, responsive landing page inside your existing stack
- Plans and sources visual assets (existing, stock, or Higgsfield-generated) with full rights tracking
- Implements technical SEO, structured data, and Core Web Vitals best practices
- Optionally creates a supporting blog/content cluster
- Produces an evidence-based landing page report

## What it doesn't do

- Generate generic templates disconnected from your product and audience
- Fabricate testimonials, logos, stats, or social proof
- Spend credits or call paid providers without your explicit approval
- Clone competitor copy, designs, or premium templates
- Modify application code during audit-only or report-only runs

## Installation

```bash
# Option 1: Install skill directly
npx skills add yash0208/claude-landing-page-studio

# Option 2: Manual install
mkdir -p ~/.claude/skills/landing-page-master
cp skills/landing-page-master/SKILL.md ~/.claude/skills/landing-page-master/SKILL.md
```

## Usage

```bash
# Full build (scan → interview → strategy → implement → QA → report)
/landing-page-master build

# Redesign existing page
/landing-page-master redesign

# Audit only (no code edits)
/landing-page-master audit

# Generate evidence-based report
/landing-page-master report

# Market research only
/landing-page-master research

# Blog/content cluster planning
/landing-page-master blog-plan

# Visual asset planning and sourcing
/landing-page-master assets

# Full build with blog cluster and visual assets
/landing-page-master build --with-blog --with-assets
```

## Supported Stacks

Any web framework. Tested patterns include:
- Next.js (App Router and Pages Router)
- Astro
- Remix
- SvelteKit
- Nuxt
- Plain HTML/CSS/JS

## Optional MCP Setup

```json
{
  "mcpServers": {
    "shadcn": { "command": "npx", "args": ["shadcn@latest", "mcp"] },
    "chrome-devtools": { "command": "npx", "args": ["-y", "chrome-devtools-mcp@latest", "--isolated", "--no-usage-statistics"] }
  }
}
```

## Optional: Higgsfield Visual Generation

Higgsfield is opt-in for AI image and video generation. Claude Code setup:

```bash
npm i -g @higgsfield/cli
higgsfield auth login
npx skills add higgsfield-ai/skills
```

The skill will never call Higgsfield without showing you a production summary first (assets to generate, reference uploads, privacy implications, estimated credit usage) and requiring your explicit approval.

## Optional: Stock Media

Stock photos and video via Pexels, Unsplash, Pixabay, or Openverse. Set API keys in your local environment (never committed):

```bash
export PEXELS_API_KEY=your_key
export UNSPLASH_ACCESS_KEY=your_key
export PIXABAY_API_KEY=your_key
```

## Recommended Design Stack

Use **one primary art director** per run, not all at once:

| Art director | Best for |
|---|---|
| Hallmark | Highly distinctive marketing, anti-template structure |
| Impeccable | Product/design context, live iteration, existing codebase |
| Anthropic Frontend Design | Lighter baseline when sufficient |

Add specialist passes on top: Emil's skills for motion polish, shadcn for component foundation, Taste for reference-board critique.

## Generated Files

```
.landing-page-studio/
  strategy/       ← PROJECT_SCAN, RESEARCH, LANDING_PAGE_BRIEF, DESIGN, COPY_DECK, SEO, PAGE_ARCHITECTURE
  reports/        ← dated landing page reports (MD + JSON)
  evidence/       ← screenshots, test output
  assets/
    source/       ← original unmodified assets
    stock/        ← downloaded stock media
    generated/    ← Higgsfield outputs
    optimized/    ← delivery-ready derivatives
    manifests/    ← asset-manifest.json
    storyboards/  ← SHOT_LIST.md, STORYBOARD.md
```

Add `.landing-page-studio/assets/source/`, `.landing-page-studio/assets/generated/`, and any local env files to `.gitignore`.

## License

MIT
