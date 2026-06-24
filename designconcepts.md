# SPEC-1-Design-Idea-Reference-Repository

## Background

You want a reusable **design idea repository** that lets you quickly reference page sections, visual treatments, animations, and implementation-ready components when instructing a coding agent.

The repository should act like a searchable catalog of “design cards,” for example:

```txt
Visual idea: illuminated glass / glowing translucent panels
Animation: Motion for React
Component pattern: drawer using shadcn/ui
Reusable implementation: shadcn-compatible component snippets
Documentation format: MDX files with optional live previews
```

The MVP is a **private GitHub repository plus a Next.js preview catalog** where every design idea is stored as an MDX file and indexed into human-readable and agent-readable formats.

---

## Requirements

### Must Have

```txt
- Store each design idea as an MDX document
- Provide a visual web catalog
- Include 100 starter design ideas
- Include both implementation snippets and agent prompts
- Support stable idea IDs
- Generate design-index.json for the UI
- Generate agent-index.json for coding agents
- Use Next.js, Tailwind, shadcn/ui, and Motion for React
- Include search and filtering
- Include idea detail pages
- Include copyable prompts
- Store the project in a private GitHub repository
- Deploy the catalog to Netlify
```

### Should Have

```txt
- 25 live preview components
- 75 screenshot or text-based previews
- Related design ideas
- Dependency lists
- Accessibility notes
- Performance notes
- Optional shadcn registry items
- GitHub Actions validation
```

### Could Have

```txt
- CLI for creating new ideas
- Figma references
- Ratings for difficulty, performance cost, and visual intensity
- Before/after examples
- Public gallery mode
```

### Won’t Have in MVP

```txt
- Full CMS
- Multi-user permissions
- AI-generated designs inside the app
- Public marketplace
- Complex approval workflows
```

---

## Method

The system is a **file-first design repository** with a **Next.js visual catalog** on top.

### Architecture

```plantuml
@startuml
skinparam componentStyle rectangle

actor "Designer / Builder" as User
actor "Coding Agent" as Agent

component "Next.js Catalog App" as App
component "MDX Design Ideas" as MDX
component "Preview Components" as Preview
component "Generated Search Index" as Search
component "Agent Reference Index" as AgentIndex
component "shadcn Registry Output" as Registry
component "Reusable UI Components" as UI
component "Motion Animation Presets" as Motion

User --> App : Browse, search, copy prompt
App --> MDX : Load design idea docs
App --> Preview : Render live previews
App --> Search : Filter by tags/category
App --> AgentIndex : Show agent-ready references

Agent --> AgentIndex : Resolve idea IDs
Agent --> MDX : Read implementation notes
Agent --> Registry : Install reusable component files

Preview --> UI
Preview --> Motion
Registry --> UI
@enduml
```

### Repository Structure

```txt
design-reference-repo/
  app/
    page.tsx
    ideas/[id]/page.tsx
    tags/[tag]/page.tsx
  content/
    ideas/
      visual.illuminated-glass-card.mdx
      animation.fade-slide-stagger.mdx
      component.mobile-filter-drawer.mdx
      section.hero-glass-gradient.mdx
  components/
    previews/
    ui/
  lib/
    design-idea-schema.ts
    load-design-ideas.ts
    search-design-ideas.ts
  registry/
    registry.json
    items/
  public/
    previews/
    generated/
      design-index.json
      agent-index.json
  prompts/
    agent-usage-rules.md
    page-composition-examples.md
  scripts/
    build-design-index.ts
    validate-design-ideas.ts
  .github/
    workflows/
      validate.yml
  netlify.toml
  README.md
```

### 100-Idea Seed Library

```txt
20 visual styles
20 animations
20 components
20 page sections
20 layout / interaction patterns
```

### Visual Styles

```txt
visual.illuminated-glass-card
visual.gradient-border-glow
visual.noise-texture-panel
visual.dark-neon-dashboard
visual.soft-clay-card
visual.frosted-navbar
visual.aurora-background
visual.mesh-gradient-hero
visual.liquid-metal-button
visual.glow-ring-avatar
visual.minimal-saas-panel
visual.depth-shadow-card
visual.holographic-stat-card
visual.paper-texture-section
visual.terminal-green-panel
visual.luxury-black-gold-card
visual.cyberpunk-panel
visual.soft-pastel-card
visual.brutalist-border-panel
visual.focus-mode-editor
```

### Animations

```txt
animation.fade-slide-stagger
animation.hover-lift-glow
animation.scroll-reveal-section
animation.magnetic-button
animation.drawer-spring-open
animation.page-blur-transition
animation.card-stack-expand
animation.accordion-smooth-open
animation.counter-number-rollup
animation.marquee-infinite-scroll
animation.cursor-follow-glow
animation.modal-scale-fade
animation.toast-slide-in
animation.tab-underline-glide
animation.hero-text-word-reveal
animation.image-parallax-scroll
animation.sidebar-width-collapse
animation.loading-orb-pulse
animation.bento-card-hover-depth
animation.command-menu-popover
```

### Components

```txt
component.mobile-filter-drawer
component.command-palette-search
component.pricing-toggle
component.feature-card-grid
component.sidebar-collapsible
component.notification-toast-stack
component.metric-stat-card
component.avatar-group
component.file-upload-dropzone
component.timeline-feed
component.multi-select-combobox
component.theme-toggle
component.searchable-data-table
component.settings-panel
component.stepper-progress
component.floating-action-button
component.inline-edit-field
component.empty-state-card
component.copy-code-block
component.ai-chat-input
```

### Page Sections

```txt
section.hero-glass-gradient
section.testimonial-marquee
section.pricing-comparison
section.feature-bento-grid
section.cta-glow-panel
section.logo-cloud
section.faq-accordion
section.stats-strip
section.integration-grid
section.before-after-showcase
section.product-screenshot-hero
section.dashboard-preview-panel
section.three-column-benefits
section.use-case-tabs
section.security-trust-section
section.newsletter-signup
section.team-card-grid
section.roadmap-timeline
section.footer-mega-links
section.onboarding-checklist
```

### Layout / Interaction Patterns

```txt
interaction.copy-to-clipboard-toast
interaction.expandable-card-detail
interaction.sticky-section-nav
interaction.inline-validation-form
interaction.multi-step-form-flow
interaction.responsive-dialog-drawer
interaction.keyboard-shortcut-overlay
interaction.drag-reorder-list
interaction.filter-chip-bar
interaction.saved-view-tabs
interaction.split-pane-resizer
interaction.contextual-command-menu
interaction.bulk-action-toolbar
interaction.hover-preview-popover
interaction.progressive-disclosure-panel
layout.dashboard-shell
layout.marketing-landing-page
layout.docs-with-sidebar
layout.auth-centered-card
layout.workspace-three-pane
```

### Stable ID Format

```txt
<kind>.<slug>
```

Examples:

```txt
visual.illuminated-glass-card
animation.fade-slide-stagger
component.mobile-filter-drawer
section.hero-glass-gradient
layout.dashboard-shell
interaction.hover-preview-popover
```

### Core Schema

```ts
import { z } from "zod";

export const DesignIdeaSchema = z.object({
  id: z.string(),
  title: z.string(),
  kind: z.enum([
    "visual",
    "animation",
    "component",
    "section",
    "layout",
    "interaction",
    "page",
  ]),
  status: z.enum(["draft", "ready", "deprecated"]),
  summary: z.string(),
  tags: z.array(z.string()),
  preview: z
    .object({
      image: z.string().optional(),
      component: z.string().optional(),
    })
    .optional(),
  dependencies: z
    .object({
      npm: z.array(z.string()).default([]),
      shadcn: z.array(z.string()).default([]),
      registryItems: z.array(z.string()).optional(),
    })
    .default({
      npm: [],
      shadcn: [],
    }),
  agent: z.object({
    instruction: z.string(),
    constraints: z.array(z.string()).default([]),
  }),
  related: z.array(z.string()).default([]),
});

export type DesignIdea = z.infer<typeof DesignIdeaSchema>;
```

### Example MDX Design Idea

```mdx
---
id: visual.illuminated-glass-card
title: Illuminated Glass Card
kind: visual
status: ready
summary: A translucent glass card with glow, blur, and subtle depth.
tags:
  - glass
  - glow
  - card
  - tailwind
  - motion
preview:
  image: /previews/illuminated-glass-card.png
  component: IlluminatedGlassCardPreview
dependencies:
  npm:
    - motion
  shadcn:
    - card
agent:
  instruction: >
    Apply visual.illuminated-glass-card to the selected card section.
    Use Tailwind, shadcn Card, and Motion hover animation.
  constraints:
    - Keep text contrast accessible
    - Respect reduced-motion preferences
    - Avoid excessive blur on mobile
related:
  - animation.hover-lift-glow
  - visual.gradient-border-glow
---

# Illuminated Glass Card

Use this for premium landing pages, AI dashboards, and feature cards.

## Agent Prompt

Apply `visual.illuminated-glass-card` to the target card section.
Use Tailwind, shadcn Card, and Motion for React.
Preserve accessibility and responsive behavior.
```

### Agent Index Shape

```json
{
  "visual.illuminated-glass-card": {
    "title": "Illuminated Glass Card",
    "kind": "visual",
    "tags": ["glass", "glow", "card", "tailwind", "motion"],
    "prompt": "Apply visual.illuminated-glass-card to feature cards using Tailwind, shadcn Card structure, and Motion hover animation.",
    "dependencies": {
      "npm": ["motion"],
      "shadcn": ["card"]
    },
    "source": "content/ideas/visual.illuminated-glass-card.mdx",
    "preview": "/previews/illuminated-glass-card.png"
  }
}
```

### Agent Usage Pattern

```txt
Use visual.illuminated-glass-card on section.hero-glass-gradient.
Use animation.fade-slide-stagger for the content reveal.
Use component.mobile-filter-drawer for mobile filters.
Follow the source MDX implementation notes from the design repository.
```

### Search and Indexing

At build time:

```txt
1. Parse all content/ideas/*.mdx
2. Validate frontmatter against DesignIdeaSchema
3. Generate public/generated/design-index.json
4. Generate public/generated/agent-index.json
```

The catalog app uses `design-index.json`.

The coding agent uses `agent-index.json`.

### Preview Strategy

```txt
100 MDX idea files
100 agent prompts
100 implementation notes
100 dependency sections
25 live React preview components
75 screenshot or text-based references
```

Live preview priority:

```txt
visual.illuminated-glass-card
visual.gradient-border-glow
visual.noise-texture-panel
visual.dark-neon-dashboard
visual.soft-clay-card

animation.fade-slide-stagger
animation.hover-lift-glow
animation.scroll-reveal-section
animation.magnetic-button
animation.drawer-spring-open

component.mobile-filter-drawer
component.command-palette-search
component.pricing-toggle
component.feature-card-grid
component.sidebar-collapsible

section.hero-glass-gradient
section.testimonial-marquee
section.pricing-comparison
section.feature-bento-grid
section.cta-glow-panel

interaction.copy-to-clipboard-toast
interaction.expandable-card-detail
interaction.sticky-section-nav
interaction.inline-validation-form
interaction.multi-step-form-flow
```

---

## Implementation

### 1. Create the Next.js App

```bash
pnpm create next-app design-reference-repo \
  --ts \
  --tailwind \
  --eslint \
  --app

cd design-reference-repo
```

### 2. Install Dependencies

```bash
pnpm add motion next-mdx-remote zod gray-matter fuse.js
pnpm add -D tsx
pnpm dlx shadcn@latest init
```

### 3. Add shadcn/ui Components

```bash
pnpm dlx shadcn@latest add button card drawer dialog badge input tabs accordion toast
```

### 4. Add Index Generation Script

Create:

```txt
scripts/build-design-index.ts
```

```ts
import fs from "node:fs";
import path from "node:path";
import matter from "gray-matter";
import { DesignIdeaSchema } from "../lib/design-idea-schema";

const ideasDir = path.join(process.cwd(), "content/ideas");
const outputDir = path.join(process.cwd(), "public/generated");

const files = fs
  .readdirSync(ideasDir)
  .filter((file) => file.endsWith(".mdx"));

const ideas = files.map((file) => {
  const raw = fs.readFileSync(path.join(ideasDir, file), "utf8");
  const parsed = matter(raw);
  const idea = DesignIdeaSchema.parse(parsed.data);

  return {
    ...idea,
    source: `content/ideas/${file}`,
    slug: idea.id,
  };
});

const designIndex = ideas.map((idea) => ({
  id: idea.id,
  title: idea.title,
  kind: idea.kind,
  status: idea.status,
  summary: idea.summary,
  tags: idea.tags,
  preview: idea.preview,
  dependencies: idea.dependencies,
  related: idea.related,
}));

const agentIndex = Object.fromEntries(
  ideas.map((idea) => [
    idea.id,
    {
      title: idea.title,
      kind: idea.kind,
      tags: idea.tags,
      prompt: idea.agent.instruction,
      constraints: idea.agent.constraints,
      dependencies: idea.dependencies,
      source: idea.source,
      preview: idea.preview?.image,
      related: idea.related,
    },
  ])
);

fs.mkdirSync(outputDir, { recursive: true });

fs.writeFileSync(
  path.join(outputDir, "design-index.json"),
  JSON.stringify(designIndex, null, 2)
);

fs.writeFileSync(
  path.join(outputDir, "agent-index.json"),
  JSON.stringify(agentIndex, null, 2)
);

console.log(`Generated ${ideas.length} design ideas.`);
```

### 5. Update `package.json`

```json
{
  "scripts": {
    "build:index": "tsx scripts/build-design-index.ts",
    "dev": "pnpm build:index && next dev",
    "build": "pnpm build:index && next build"
  }
}
```

### 6. Catalog Homepage Behavior

```txt
- Load design-index.json
- Show search input
- Show filters by kind and tag
- Render idea cards
- Link each card to /ideas/[id]
- Show copyable ID and agent prompt shortcut
```

### 7. Idea Detail Page Behavior

```txt
- Title
- Summary
- Stable reference ID
- Preview image or live preview
- MDX body
- Agent prompt
- Dependencies
- Related ideas
- Copy buttons for ID and prompt
```

Suggested route:

```txt
GET /ideas/visual.illuminated-glass-card
```

### 8. Agent Usage Rules

Create:

```txt
prompts/agent-usage-rules.md
```

```md
# Agent Usage Rules

When a user references a design idea ID, resolve it from:

public/generated/agent-index.json

Then read the source MDX file listed in the index.

## Required Behavior

- Preserve the referenced design intent.
- Use listed dependencies only unless the user asks otherwise.
- Respect accessibility notes.
- Respect performance notes.
- Do not invent incompatible styles.
- When multiple ideas are combined, merge them conservatively.

## Example

User instruction:

Use `visual.illuminated-glass-card`, `animation.fade-slide-stagger`,
and `component.mobile-filter-drawer`.

Agent behavior:

1. Read all three entries.
2. Merge dependencies.
3. Apply the visual style to the relevant section.
4. Use the animation preset for reveal behavior.
5. Use the drawer component only for the requested mobile interaction.
```

### 9. Optional shadcn Registry Items

Recommended MVP registry items:

```txt
illuminated-glass-card
mobile-filter-drawer
feature-card-grid
pricing-toggle
sidebar-collapsible
copy-code-block
ai-chat-input
dashboard-shell
hero-glass-gradient
cta-glow-panel
```

### 10. Netlify Configuration

Create:

```txt
netlify.toml
```

```toml
[build]
  command = "pnpm build"
  publish = ".next"

[build.environment]
  NODE_VERSION = "22"
  NEXT_TELEMETRY_DISABLED = "1"
```

### 11. GitHub Actions Validation

Create:

```txt
.github/workflows/validate.yml
```

```yaml
name: Validate Design Repository

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 9

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm

      - name: Install dependencies
        run: pnpm install

      - name: Generate indexes
        run: pnpm build:index

      - name: Build app
        run: pnpm build
```

### 12. GitHub Push Commands

```bash
git init
git add .
git commit -m "Initial design reference repository MVP"

git branch -M main
git remote add origin git@github.com:<your-username>/design-reference-repo.git
git push -u origin main
```

### 13. Netlify Deployment Steps

```txt
1. New project
2. Import from GitHub
3. Select design-reference-repo
4. Framework preset: Next.js
5. Build command: pnpm build
6. Publish directory: .next
7. Deploy
```

---

## Milestones

### Milestone 1 — Repository Foundation

```txt
- Next.js app created
- Tailwind configured
- shadcn/ui initialized
- Motion for React installed
- MDX support added
- Base folder structure committed
```

Acceptance criteria:

```txt
- App runs locally
- Homepage route loads
- /content/ideas directory exists
- Schema file exists
```

### Milestone 2 — Schema and Indexing

```txt
- Zod schema for design ideas
- MDX frontmatter parser
- build-design-index.ts script
- design-index.json generated
- agent-index.json generated
```

Acceptance criteria:

```txt
- Invalid MDX frontmatter fails validation
- Duplicate IDs fail validation
- Generated index includes all valid ideas
- Agent index includes prompt, dependencies, source path, and related ideas
```

### Milestone 3 — 100 Seed Design Ideas

```txt
- 20 visual style MDX files
- 20 animation MDX files
- 20 component MDX files
- 20 page section MDX files
- 20 layout / interaction MDX files
```

Acceptance criteria:

```txt
- Exactly 100 MDX files exist
- Every file has a stable ID
- Every file has an agent prompt
- Every file has implementation notes
- Every file has tags
- Every file passes schema validation
```

### Milestone 4 — Catalog UI

```txt
- Catalog homepage
- Search input
- Kind filter
- Tag filter
- Design idea cards
- Copyable stable IDs
```

Acceptance criteria:

```txt
- User can browse all 100 ideas
- User can filter by category
- User can search by keyword
- User can copy idea IDs
- Catalog works without a database
```

### Milestone 5 — Detail Pages and Agent Prompts

```txt
- /ideas/[id] route
- Rendered MDX body
- Agent prompt section
- Dependencies section
- Related ideas section
- Copy prompt button
```

Acceptance criteria:

```txt
- Every design idea has a working detail page
- Prompt can be copied
- Dependencies are visible
- Related ideas link correctly
- Agent-facing reference is clear and complete
```

### Milestone 6 — 25 Live Preview Components

```txt
- 5 visual style previews
- 5 animation previews
- 5 component previews
- 5 page section previews
- 5 layout / interaction previews
```

Acceptance criteria:

```txt
- 25 live preview components render successfully
- Motion examples respect reduced-motion where needed
- shadcn components are used consistently
- Remaining 75 ideas have screenshot or text preview fallback
```

### Milestone 7 — Agent Usage Rules

```txt
- prompts/agent-usage-rules.md
- prompts/page-composition-examples.md
- public/generated/agent-index.json
- Example combined prompts
```

Acceptance criteria:

```txt
- Agent can resolve an idea ID to its source MDX file
- Agent can combine multiple ideas
- Agent can identify required dependencies
- Agent can preserve constraints and accessibility notes
```

### Milestone 8 — Optional shadcn Registry

```txt
- registry/registry.json
- 10 registry item files
- Registry documentation
```

Acceptance criteria:

```txt
- Registry items validate
- Reusable component files are included
- Dependencies are declared correctly
- Registry can be consumed by future projects
```

### Milestone 9 — GitHub and Netlify Deployment

```txt
- Create private GitHub repository
- Push MVP to GitHub
- Add GitHub Actions validation
- Add netlify.toml
- Connect GitHub repo to Netlify
- Deploy private catalog on Netlify
```

Acceptance criteria:

```txt
- Repository exists on GitHub
- Netlify is connected to the GitHub repo
- main branch triggers production deploy
- pnpm install succeeds
- pnpm build succeeds
- design-index.json generates during build
- agent-index.json generates during build
- Catalog is accessible on Netlify URL
```

### Milestone 10 — MVP Acceptance Review

```txt
- Final QA checklist
- Sample agent instruction tests
- 5 composed page examples
- Documentation README
```

Acceptance criteria:

```txt
- User can find a design idea in under 30 seconds
- User can copy an agent prompt
- Agent can implement a referenced design idea
- All 100 ideas are indexed
- 25 live previews work
- Repository is ready for ongoing expansion
```

---

## Gathering Results

### MVP Success Criteria

The system should be considered successful when it helps you quickly reference design ideas and reliably instruct your coding agent.

Success is measured across four areas:

```txt
1. Discoverability
2. Agent usability
3. Implementation quality
4. Repository maintainability
```

### Discoverability Metrics

```txt
- Time to find a relevant idea: under 30 seconds
- Search returns useful results for common terms like glass, drawer, hero, pricing, animation
- Filters work by kind, tag, dependency, and status
- Related ideas help combine patterns
```

Validation searches:

```txt
- illuminated glass
- mobile drawer
- pricing toggle
- hero section
- fade animation
- dashboard layout
```

Expected result:

```txt
Each search should return at least one highly relevant design idea.
```

### Agent Usability Test Prompts

```txt
Use visual.illuminated-glass-card on the feature cards section.

Use animation.fade-slide-stagger and section.hero-glass-gradient
to build a landing page hero.

Use component.mobile-filter-drawer with interaction.responsive-dialog-drawer
for a product listing page.

Use layout.dashboard-shell, component.sidebar-collapsible,
and visual.dark-neon-dashboard for an admin dashboard.

Use component.pricing-toggle, section.pricing-comparison,
and animation.hover-lift-glow for a SaaS pricing page.
```

Success criteria:

```txt
- Agent resolves each referenced ID
- Agent reads the correct MDX source
- Agent includes required dependencies
- Agent follows constraints
- Agent preserves accessibility notes
- Agent does not invent unrelated visual styles
```

### Implementation Quality Checklist

```txt
- Components are responsive
- Text contrast is acceptable
- Animations are subtle and not distracting
- Reduced-motion behavior is respected
- shadcn/ui primitives are used where specified
- Motion is only used where animation is needed
- Tailwind classes are understandable
- Components can be copied into another project
```

Accessibility checks:

```txt
- Keyboard navigation works
- Drawer/Dialog focus behavior works
- Buttons and controls have accessible labels
- Animation does not block interaction
- Color and glow effects do not reduce readability
```

Performance checks:

```txt
- No excessive blur on large mobile surfaces
- No unnecessary client components
- No heavy animation loops unless explicitly needed
- Preview components lazy-load where possible
- Catalog remains fast with 100 ideas
```

### Repository Maintainability Checks

```txt
- New MDX files can be added from a template
- Invalid files fail schema validation
- Duplicate IDs fail validation
- Related IDs are verified
- Deprecated ideas stay searchable but are visually marked
- Generated indexes update during build
```

Recommended ongoing process:

```txt
1. Add new idea from MDX template
2. Assign stable ID
3. Add tags, agent prompt, and implementation notes
4. Add preview image or live preview
5. Run validation
6. Commit to repository
7. Deploy catalog
```

### Final MVP Acceptance Criteria

```txt
- 100 design idea MDX files exist
- 100 agent prompts exist
- 100 implementation notes exist
- 25 live previews exist
- 75 fallback previews exist
- design-index.json generates successfully
- agent-index.json generates successfully
- Catalog search works
- Tag filtering works
- Idea detail pages work
- Copy ID works
- Copy prompt works
- Agent can use at least 5 combined prompt tests
```

---

## Need Professional Help in Developing Your Architecture?

Please contact me at [sammuti.com](https://sammuti.com) :)
