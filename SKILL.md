---
name: website-to-design-skill
description: Reverse-engineers a live website's design and interaction system (CSS variables, light/dark tokens, surfaces, shadows, gradients, radii, typography, motion timings, component patterns) into a new, production-grade Agent Skill with SKILL.md plus references. Use this whenever the user gives a URL and wants to "clone the design system", "extract tokens", "turn this site's style into a skill", "make a skill from this website", "analyze this site's UI/animations", or asks to document a site's look and feel for reuse, even if they do not say the word "skill".
---

# Website → Design Skill

Turn a live website into a reusable design-and-interaction skill without inventing values.

## Inputs
Collect (ask only for what is missing; do not block on optional ones):
- `WEBSITE_URL` (required)
- `SKILL_NAME` (default: derive from domain, kebab-case + `-design-system`)
- `TARGET_STACK` (default: React + Tailwind CSS v4 + motion/react; or "match the source site")
- `PRIORITY`: `breadth` (all component categories) or `depth` (4–6 components, exact timings). Default: breadth.
- Optional: pasted DevTools output (highest-trust source)

## Workflow

### 1. Feasibility check (report before writing)
Fetch the page, then its linked stylesheets and key scripts. See `references/extraction-playbook.md`.
Tell the user briefly: what was retrieved, what could not be (computed styles, live animation capture, theme toggling, hover/focus states), whether the site is client-rendered or has minified CSS, and how dark mode is switched.
Without a headless browser, say so plainly and offer the DevTools snippets from the playbook so the user can supply exact values.

### 2. Extract
Follow the checklist in `references/extraction-playbook.md`: CSS custom properties (light and dark), surfaces/gradients/shadows, borders and radii, fonts, type scale, spacing/component sizes, transitions/keyframes/easings, component DOM structures.

### 3. Label provenance
Tag every value **[E]** extracted, **[I]** inferred (state evidence), or **[U]** unverified. Never present inferred values as measured. Never fall back to generic Tailwind defaults silently; if a value is missing, record it under Known Gaps.

### 4. Write the generated skill
Follow `references/output-spec.md` exactly for structure, sections, and component rules. Create real files in `<SKILL_NAME>/`, then present them.

### 5. Self-check before delivering
- Frontmatter has `name` and a trigger-rich `description`
- Every token has light + dark values and a provenance tag
- No hardcoded colors inside component examples
- Every component honors reduced motion, has no layout shift, passes `className` last
- Known Gaps section lists all [U] items
- No proprietary font files, icons, logos, or images embedded; fonts named with licensed/open alternatives

## Legal
Document tokens and patterns only. Name fonts rather than embedding them.
