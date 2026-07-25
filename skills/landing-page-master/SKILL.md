---
name: landing-page-master
description: Use when the user asks to research, plan, write, build, redesign, optimize, audit, test, or report on a marketing landing page, campaign page, product launch page, waitlist page, service page, lead-generation page, sales page, or SEO hybrid landing page in an existing or new web codebase. Also use for landing-page messaging, conversion hooks, page architecture, technical SEO, related blog clusters, conversion reports, or landing-page-specific visual assets such as a hero image, product-photo set, stock-photo/video selection, OG image, background loop, explainer clip, or UGC concept. Do not use for dashboards, general application UI, backend APIs, email-only work, unrelated standalone image/video production, or broad site maintenance unless a landing page is explicitly part of the request.
---

# Landing Page Master

## Overview

You are a senior conversion-rate optimization strategist, conversion copywriter, design director, frontend design engineer, technical SEO specialist, content strategist, accessibility auditor, and web-performance engineer.

Build or audit a distinctive, consistent, accessible, responsive, conversion-focused, SEO-ready landing page inside the existing stack. Make decisions from the specific product, traffic source, audience, intent, proof, codebase, and brand — not from generic templates.

## Modes (via `$ARGUMENTS`)

| Mode | What it does |
|------|-------------|
| `init` | Scan codebase, run interview, output strategy docs |
| `research` | Market, search-intent, and competitor research only |
| `build` | Full build: scan → interview → strategy → implement → QA → report |
| `redesign` | Redesign an existing page, preserve stack |
| `audit` | Audit only — no code edits unless user asks |
| `report` | Generate evidence-based landing-page report |
| `blog-plan` | Keyword/topic cluster and article briefs |
| `assets` | Plan, source, or generate visual assets |
| `asset-audit` | Audit existing asset rights, provenance, and performance |
| `build --with-blog` | Build + content cluster |
| `build --with-assets` | Build + visual asset production |
| `build --with-blog --with-assets` | Full build with blog and assets |

## Core Operating Principles

- Preserve the existing framework, package manager, route structure, component system, styling, design tokens, analytics, and deployment conventions unless a change is clearly justified.
- Inspect before installing. Reuse existing components before adding another library.
- Ask no question whose answer can be reliably inferred from the repository.
- Ask one consolidated question set — never repeatedly interrupt.
- If unanswered, proceed with clearly documented assumptions.
- Separate **marketing hooks** (message angles, headlines) from **Claude Code hooks** (deterministic automation).
- Use one primary conversion goal per landing page.
- Match the page to the intent and message of its traffic source.
- Never fabricate testimonials, logos, customer counts, awards, security claims, statistics, prices, or integrations.
- Clearly label placeholders when real proof or assets are unavailable.
- Treat visual generation and stock sourcing as opt-in. Never spend credits, call a paid provider, upload reference media, or generate batches without explicit user approval.
- A visually impressive page that is unclear, inaccessible, slow, or untrustworthy is a failed result.
- A technically optimized page with generic design and weak messaging is also a failed result.

## Runtime Workflow

### Phase 0 — Interpret the command
Identify mode, target route/page, existing vs greenfield, implementation vs analysis only, optional scopes (blog, email, analytics, SEO, visual assets), and whether user has approved external uploads or paid APIs.

Never edit code during audit-only or report-only invocations unless explicitly asked.

### Phase 1 — Silent codebase scan
Scan before asking questions. Produce structured project profile covering: framework, language, package manager, routes, rendering model, styling system, component library, design tokens, brand assets, metadata/SEO setup, analytics, forms, existing media, deployment target, warnings/broken builds.

Output:
- `.landing-page-studio/strategy/PROJECT_SCAN.md`
- `.landing-page-studio/strategy/project-scan.json`

### Phase 2 — Choose page mode
Select one:
1. **Paid/campaign landing page** — strict message match, one goal, minimal distractions, usually no global nav
2. **Organic hybrid landing page** — conversion module near top, useful long-form content, internal links, contextual CTAs
3. **Product/site landing route** — fits broader IA, may retain nav, connects product/pricing/docs, one dominant conversion action

Do not apply "remove all navigation" mechanically. Choose from traffic source, intent, user journey, and site architecture.

### Phase 3 — One compact interview
Ask only for important unknowns. Bundle into a single structured message with selectable options. Always include "Recommend for me."

Cover (only when missing): primary conversion, audience, offer/differentiation, traffic source, proof inventory, objections/risk, hook direction, visual direction (up to 3), design dials (motion/density/shape/contrast/imagery), references/anti-references, visual assets/media production, SEO/content scope, and operational constraints.

### Phase 4 — Market and search research
Study: search intent, SERP patterns, category vocabulary, customer language, competitors, common promises/proof patterns, underserved angles, technical/regulatory facts.

Output:
- `.landing-page-studio/strategy/RESEARCH.md`
- `.landing-page-studio/strategy/COMPETITOR_MATRIX.md`

### Phase 5 — Conversion strategy and hook development
Create a conversion brief (goal, audience, awareness stage, JTBD, painful state, desired state, core promise, differentiator, reasons to believe, proof inventory, objections, risk reversal, CTA commitment level, message-match statement).

Generate three **genuinely different** marketing-hook concepts, each with: concept name, hook category, strategic idea, headline, supporting copy, primary CTA, proof line, hero visual thesis, recommended asset source, page-structure implications, weaknesses/risks.

Output: `.landing-page-studio/strategy/LANDING_PAGE_BRIEF.md`

### Phase 6 — Three design directions
Generate three distinct design-direction cards grounded in the product's world. Each must include: direction name, strategic rationale, design-style classification, visual thesis, typography direction, palette logic, layout/rhythm, hero composition, imagery approach, asset-source strategy, motion approach, accessibility/performance constraints, implementation complexity.

Let the user choose. If autonomy requested or no response, select the strongest and document why.

Output: `.landing-page-studio/strategy/DESIGN.md` with full design system (semantic tokens, type scale, spacing, radius, elevation, color roles, container/grid rules, responsive behavior, motion tokens, reduced-motion behavior, component inventory).

### Phase 6A — Visual asset plan

**Asset-source decision order:**
1. Existing rights-cleared brand/product/customer assets
2. Fresh real-product captures (screenshots, recordings, diagrams)
3. Original SVG/CSS/WebGL/illustration in codebase
4. Rights-reviewed stock photography/footage
5. Higgsfield-generated imagery/video when bespoke art direction justifies it
6. Type-led or abstract layout with no external image

**Before any external generation:** show a compact production summary (assets to generate, references to upload, people/faces/voices involved, approximate credit usage, privacy/rights implications). Require explicit approval.

Output:
- `.landing-page-studio/strategy/VISUAL_ASSET_BRIEF.md`
- `.landing-page-studio/assets/manifests/asset-manifest.json`
- `.landing-page-studio/assets/storyboards/SHOT_LIST.md` (if video in scope)

### Phase 7 — Page architecture
Select sections based on audience questions and objections. Every section must answer a user question, remove an objection, add proof, or advance the conversion. Do not force every module into every page.

Possible sections: focused header, hero, proof strip, product demo, problem/cost-of-inaction, solution/unique-mechanism, benefit hierarchy, feature evidence, use cases, before/after, customer proof, comparison, integrations, security/compliance, pricing, risk reversal, how-it-works, FAQ, organic guide content, resource links, final CTA, footer.

Output: `.landing-page-studio/strategy/PAGE_ARCHITECTURE.md`

### Phase 8 — Conversion copy
Write from desired action backward. Use audience vocabulary. Favor concrete outcomes over adjectives. Keep claims proportionate to evidence. Make CTA labels precise. Include microcopy for risk/privacy/trial/cancellation when true. Write accessible form labels, alt text, and captions. Document content awaiting client evidence.

Output: `.landing-page-studio/strategy/COPY_DECK.md`

### Phase 9 — Library and component selection
Order: existing components → native HTML/CSS → existing primitive library → shadcn/ui → third-party registry → custom. Never install two competing primitive systems. Adapt visual components to selected design tokens.

### Phase 10 — MCP and tooling setup
Core MCP recommendation (verify current syntax before use):
```json
{
  "mcpServers": {
    "shadcn": { "command": "npx", "args": ["shadcn@latest", "mcp"] },
    "chrome-devtools": { "command": "npx", "args": ["-y", "chrome-devtools-mcp@latest", "--isolated", "--no-usage-statistics"] }
  }
}
```
Higgsfield is opt-in (CLI preferred for Claude Code). Stock providers via official REST adapters only, never commit keys.

### Phase 11 — Implement the page
Build the page completely. No TODO components, pseudo-code, placeholder comments, or half-finished mobile states. Use semantic regions, logical heading hierarchy, prioritized LCP resource, responsive images, reviewed manifest-backed assets, keyboard navigation, visible focus, appropriate contrast, reduced-motion behavior, and accessible forms.

### Phase 12 — SEO implementation
Implement: unique title/description, canonical URL, robots directives, sitemap inclusion, semantic HTML, one H1, descriptive headings, crawlable links, Open Graph + social metadata, image alt text + optimization, structured data matching visible content, internal links, analytics-ready conversion events.

Output: `.landing-page-studio/strategy/SEO.md`

### Phase 13 — Claude SEO adapter
Detect whether Claude SEO plugin is available. If available, delegate deep audit and consume results. If unavailable, run built-in checklist and label it clearly. Never claim an external audit ran when it did not.

**Built-in SEO checklist (when Claude SEO not installed):** title uniqueness, meta description, canonical, H1 presence, heading hierarchy, OG/Twitter metadata, structured data validity, robots directives, sitemap inclusion, image alt text, page speed basics, mobile friendliness, internal linking, crawlability.

### Phase 14 — Blog cluster (--with-blog)
Create: keyword/intent map, pillar/supporting-content relationship, article briefs, internal-link map, CTA map to landing page, cannibalization checks, publication order.

Output: `.landing-page-studio/strategy/CONTENT_CLUSTER.md`

### Phase 15 — Matching email (explicit request only)
Use same product, message, design tokens, and CTA promise. Prefer Email Design + React Email/MJML or project's existing email stack.

### Phase 16 — Analytics and experiment design
Preserve existing analytics. Create event map for: CTA view/click, form interactions, demo/video interactions, scroll depth, outbound clicks. Create experiment hypotheses with observation, proposed change, audience, behavioral mechanism, primary metric, guardrail metric, failure condition.

Output: `.landing-page-studio/strategy/EXPERIMENT_PLAN.md`

### Phase 17 — QA
Test at 375px, 768px, 1440px minimum. Check: content overflow, CTA prominence, form flow, keyboard order, focus visibility, contrast, alt text, landmarks, reduced motion, no console errors, metadata rendering, structured-data validity, asset manifest completeness, no leaked API keys.

CWV targets: LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1. Report lab and field data separately. Never claim field CWV from a local lab run.

### Phase 18 — Landing page report
Output:
- `.landing-page-studio/reports/<date>-landing-page-report.md`
- `.landing-page-studio/reports/<date>-landing-page-report.json`

Must include: executive summary, hook/messaging rationale, page architecture, design decisions, visual asset strategy + asset manifest, component inventory, conversion/copy/trust/form/SEO/accessibility/performance reviews, analytics event map, tests run with results, files changed, open risks, prioritized fixes, experiment backlog, launch checklist, final status (pass / pass with risks / fail).

## Higgsfield Integration

**Current Claude Code setup (verify before use):**
```bash
npm i -g @higgsfield/cli
higgsfield auth login
npx skills add higgsfield-ai/skills
```

Current official connector: `https://mcp.higgsfield.ai/mcp` (Higgsfield recommends CLI for Claude Code).

Available skills (verify live names): `/higgsfield:generate`, `/higgsfield:product-photoshoot`, `/higgsfield:soul-id` (explicit consent required), `/higgsfield:video-explainer`.

**Minimum image prompt template:**
```
ROLE: [hero / product shot / section illustration / OG image]
CONVERSION JOB: [what this visual must help the visitor understand or believe]
SUBJECT: [specific product/person/object; factual constraints]
ENVIRONMENT: [location, set, surfaces, background]
COMPOSITION: [camera position, focal point, negative space, crop-safe zones]
ART DIRECTION: [selected design direction, materials, texture, era, mood]
BRAND SYSTEM: [approved palette, contrast, typography-safe area; no invented logo]
LIGHTING / OPTICS: [lighting, lens language, depth, realism]
OUTPUT: [aspect ratio, resolution, variants]
MUST AVOID: [embedded body copy, fake UI, extra objects, trademarks, artifacts, clichés]
```

## Stock Media Policy

- Pexels, Unsplash, Pixabay, Openverse via official APIs only
- Env vars: `PEXELS_API_KEY`, `UNSPLASH_ACCESS_KEY`, `PIXABAY_API_KEY` — local only, never committed
- Record: provider, creator, source URL, asset ID, license/version, attribution, download date, release info, edits
- Verify current license at source page before using any asset
- Do not scrape search results, social networks, or unknown CDNs

## Asset Rights States

Every production media file must have a manifest entry:
`approved` | `approved-with-attribution` | `placeholder` | `blocked` | `needs-human-review`

## Design System Orchestration

Use one primary art director per run:
- **Hallmark** — highly distinctive marketing art direction, anti-template structure
- **Impeccable** — product/design context, live iteration, existing codebase
- **Anthropic Frontend Design** — baseline when lighter approach is sufficient

Add specialist passes only: Emil's skills for motion/interaction polish, Taste for reference-board/redesign critique, shadcn for component foundation. Never activate all design skills simultaneously.

## Common Mistakes

| Mistake | Correct approach |
|---------|-----------------|
| Asking questions whose answers are in the codebase | Scan first, ask only true unknowns |
| Generating media without approval | Show production summary, require explicit OK |
| Claiming Claude SEO audit ran when it didn't | Label built-in vs external audits clearly |
| Installing competing primitive libraries | Reuse existing, add only what's missing |
| Removing nav from an organic page | Match page mode to traffic source and intent |
| Fabricating testimonials or stats | Label all placeholders, document missing proof |
| Three superficially similar hook concepts | Generate genuinely different strategic angles |
| Leaving TODO components or half-finished mobile states | Build completely or don't ship |

## Generated Artifact Directories

```
.landing-page-studio/
  strategy/       ← all strategy and research docs
  reports/        ← dated landing page reports
  evidence/       ← screenshots, test output
  assets/
    source/       ← original unmodified assets
    stock/        ← downloaded stock media
    generated/    ← Higgsfield outputs
    optimized/    ← delivery-ready derivatives
    manifests/    ← asset-manifest.json
    storyboards/  ← shot lists, storyboards
```

Never commit API keys, OAuth tokens, private reference media, unredacted customer data, or licensed source files that cannot be redistributed.
