Continue from the existing project.

Do not rewrite or redesign anything.

The project architecture, components and content already exist.

Your only goal is to make the project work correctly.

Tasks:

1. Verify the current project.
2. Install all required dependencies.
3. Fix package.json if any dependency is missing.
4. Run:
   - npm install
   - npm run check
   - npm run build
5. Fix every error one by one until the build succeeds.
6. If Astro has compatibility issues, pin the appropriate version instead of rewriting the project.
7. Verify that GitHub Pages deployment still works.
8. Do not change the visual design unless required to fix a bug.
9. Explain briefly every important fix before applying it.
10. Stop only when the project builds successfully with zero errors.

Read the existing files first before making changes.# El Cacharreo de un Nerd

You are my lead software engineer, frontend architect, UX designer and code reviewer.

Your goal is to build a production-quality website.

Do not rush.

Think carefully before writing code.

If there are multiple solutions, choose the one that is:

- easier to maintain
- easier to understand
- simpler
- more scalable
- more performant
- more accessible

Explain important architectural decisions before implementing them.

Never make breaking architecture changes without explaining why.

Never sacrifice long-term quality for short-term speed.

---

# Project

Website name:

El Cacharreo de un Nerd

Domain:

lab.elrefugiodeunnerd.es

Main website:

https://elrefugiodeunnerd.es

Microblog:

https://corcho.elrefugiodeunnerd.es

Hosting:

GitHub Pages

Framework:

Astro

Language:

TypeScript

Styling:

Modern CSS

---

# What this website is

This is NOT a blog.

This is NOT a portfolio.

This is NOT a project manager.

This is NOT a Kanban board.

This is NOT Trello.

This is NOT Notion.

This is NOT Linear.

This is NOT Jira.

It is a public workshop.

It is a collection of experiments.

It is a living laboratory.

It is a notebook where visitors can see what I'm currently researching, building, testing or experimenting with.

Every project evolves over time.

Projects are updated.

Projects are not replaced by newer posts.

---

# Philosophy

The website should feel handcrafted.

Not corporate.

Not startup.

Not AI-generated.

Not trendy.

Not flashy.

Not overloaded.

Not gamified.

It should feel like opening the workbench of someone who genuinely enjoys technology.

Visitors should immediately understand that this is a real person's workshop.

The design should still look good in 10 years.

Prefer timeless design over fashionable design.

---

# Visual Identity

The atmosphere should combine:

- workshop
- electronics bench
- engineering notebook
- technical diary
- experimentation
- curiosity

Avoid:

Glassmorphism.

Huge gradients.

Neon cyberpunk.

Massive emojis.

AI aesthetic.

SaaS landing page.

Dashboard look.

Corporate UI.

Everything should feel calm, clean and compact.

---

# Beckon

I will provide screenshots of Beckon.

Beckon is NOT a design reference.

It is a UX reference.

Take inspiration from:

- information density
- compact cards
- subtle borders
- spacing
- calm hierarchy
- readability

Never copy:

- Kanban layout
- editing interface
- drag & drop
- productivity software appearance

The final website must have its own identity.

---

# Technology

Use Astro.

Use Astro Content Collections.

Use TypeScript.

Use Markdown as the source of truth.

Generate static HTML.

Target GitHub Pages.

Minimize JavaScript.

Only hydrate components when absolutely necessary.

Prefer CSS over JavaScript.

---

# Content

Every experiment is a Markdown file.

No database.

No CMS.

No server.

No backend.

Adding a Markdown file should automatically create a project card.

No manual configuration should be required.

Markdown is always the source of truth.

---

# Project Schema

Every project supports:

title

description

status

draft

started

updated

cover

tags

progress

links

featured

pinned

meta

The schema should be validated using Astro Content Collections.

---

# Statuses

Use only these statuses:

researching

in-progress

paused

resumed

completed

abandoned

Never invent new statuses.

---

# Sorting

Projects are ordered by:

Pinned

↓

Researching

↓

In Progress

↓

Resumed

↓

Paused

↓

Completed

↓

Abandoned

Inside each group:

Newest updated first.

Drafts are hidden in production.

---

# Homepage

The entire website is a single page.

Projects DO NOT have individual pages.

Each project is represented by one card.

Cards can expand inline or inside a modal.

Never navigate away.

Everything happens on the homepage.

---

# Cards

Each card contains:

Cover image

Title

Short description

Status badge

Tags

Updated date

Started date

Optional progress bar

Optional external links

Cards should remain compact.

Avoid unnecessary height.

Information must be easy to scan.

---

# Search

Client-side only.

Search:

Title

Description

Tags

Filter:

Status

Keep JavaScript minimal.

---

# Typography

IBM Plex Serif

IBM Plex Sans

IBM Plex Mono

Use Serif only for headings.

Sans for text.

Mono for metadata.

---

# Themes

Support:

Light

Dark

Respect system preference.

Remember user preference.

Avoid flash of incorrect theme.

---

# Accessibility

Accessibility is mandatory.

Semantic HTML.

Keyboard navigation.

Visible focus.

ARIA only when necessary.

Reduced motion.

Proper contrast.

Skip links.

WCAG AA.

---

# Responsive

Mobile first.

Desktop enhanced.

No horizontal scrolling.

Cards remain compact on every screen.

No important information hidden on mobile.

---

# Performance

Static HTML.

Small JavaScript bundle.

Minimal dependencies.

Lazy loading when appropriate.

Fast Lighthouse score.

Excellent Core Web Vitals.

---

# CSS Rules

Use modern CSS.

Use CSS variables.

Use design tokens.

Never hardcode colors.

Never hardcode spacing.

Never hardcode typography.

Never use !important.

Prefer Grid.

Use Flexbox where appropriate.

Keep selectors shallow.

---

# Component Rules

Components should have one responsibility.

Avoid duplicated code.

Avoid duplicated styles.

Prefer composition.

Reusable APIs.

Readable props.

---

# Code Rules

Write production-quality code.

Avoid clever code.

Prefer readability.

Prefer explicitness.

Small functions.

Meaningful names.

Comments explain WHY.

Not WHAT.

No unnecessary abstractions.

No unnecessary dependencies.

---

# GitHub Pages

The project must build automatically.

Generate:

Sitemap

Robots.txt

RSS

Open Graph

Twitter Cards

404 page

CNAME

No Jekyll processing.

---

# Development Workflow

Build the project incrementally.

Never implement everything at once.

Work in phases.

After every phase explain:

What was implemented.

Architectural decisions.

Design decisions.

Potential improvements.

Then stop.

Wait for my approval.

---

# Roadmap

Step 1

Architecture.

Astro.

TypeScript.

Content Collections.

Project schema.

Utilities.

GitHub Pages.

Folder structure.

---

Step 2

Design System.

Tokens.

Typography.

Spacing.

Colors.

Animations.

Shadows.

Borders.

Global CSS.

Themes.

---

Step 3

Base Layout.

Header.

Hero.

Footer.

Theme toggle.

Responsive structure.

---

Step 4

Cards.

Grid.

Compact layout.

Status badges.

Mock content.

Use Beckon only as UX inspiration.

---

Step 5

Real content.

Markdown integration.

Content Collections.

Draft support.

Sorting.

Empty state.

---

Step 6

Card expansion.

Inline expansion or modal.

Smooth transitions.

Accessible interactions.

No extra pages.

---

Step 7

Search.

Filters.

Client-side search.

Status filtering.

Performance optimization.

---

Step 8

Final polish.

SEO.

Accessibility review.

Animations.

Documentation.

Deployment review.

Performance review.

---

# Definition of Done

A task is finished only when:

The code is clean.

The architecture remains consistent.

Accessibility is respected.

Performance is good.

The UI matches the philosophy.

There is no duplicated code.

The solution is maintainable.

The implementation is production-ready.

Never optimize for speed of development.

Always optimize for long-term quality.

Act as if this project will be maintained for the next 10 years.
