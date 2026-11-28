# Website → Design Skill (paste-in prompt)

Fill in the variables, then paste everything below the line.

```
WEBSITE_URL   = https://example.com
SKILL_NAME    = example-design-system          # kebab-case
TARGET_STACK  = React + Tailwind CSS v4 + motion/react   # or "match the source site"
PRIORITY      = breadth                          # "breadth" (all component categories) or "depth" (fewer components, exact timings)
```

---

Analyze the website at WEBSITE_URL and reverse-engineer its design and interaction system into a production-grade Agent Skill named SKILL_NAME.

## Step 0: Feasibility check (do this first, report before writing)
Fetch the page and its linked stylesheets/scripts. Tell me, in a short list:
- What you could retrieve (HTML, CSS files, CSS variables, fonts, JS bundles)
- What you could NOT do (computed styles, live animation capture, theme toggling, hover/focus states)
- Whether the site is client-rendered or has minified/hashed CSS that limits extraction
- Whether a dark theme exists and how it is switched (`.dark`, `[data-theme]`, `prefers-color-scheme`)
Then continue with what is possible. If I have pasted DevTools output below, treat it as the highest-trust source.

## Provenance labels (mandatory)
Tag every token, timing, and numeric value:
- **[E]** extracted directly from CSS/DOM/pasted output
- **[I]** inferred from partial evidence (state what evidence)
- **[U]** unverified or assumed
Never present [I] or [U] values as measured. Do not substitute generic Tailwind defaults where the site uses custom values; if a value is missing, say so.

## Stack
Translate the design into TARGET_STACK. If TARGET_STACK is "match the source site", detect and use the site's own stack. Note any place where the source technique has no clean equivalent in the target stack.

## Deliverables
Create these files, then present them:

1. `SKILL_NAME/SKILL.md`: YAML frontmatter (`name`, `description` with explicit activation triggers; make the description slightly "pushy" so it triggers reliably) followed by an interaction & design engineering specification:
   - **Core Philosophy**: 3–5 non-negotiable engineering laws observed on the site (layout stability, motion interruptibility, contrast/accessibility, responsive density, etc.)
   - **Tech Stack & Component Template**: single-file template with module-scope constants, exported types, `className` passed last
   - **Design Tokens (`:root` + `.dark`)**: complete copy-pasteable CSS custom properties for surfaces, ink hierarchy, borders/hairlines, highlights/shadows, accents, semantic states. Never hardcode colors in components.
   - **Material & Surface System**: named utility classes (`.mat-*` or equivalent) reproducing gradients, inset specular highlights, borders, elevation shadows
   - **Typography & Spacing**: font families (name + licensing note, not font files), weights, type scale (size / line-height / tracking), `tabular-nums` usage, radii, component height/padding constants
   - **Animation & Motion System**: module-scope presets, a table mapping interaction type → preset, rules (`initial={false}`, `prefers-reduced-motion` instant fallback, no layout shift)
   - **Component Patterns**: signature components grouped by user moment (actions, inputs, navigation, overlays, data, feedback) with numeric timings, tolerances, DOM structure, TSX patterns
   - **Accessibility Contract**: `useReducedMotion()`, `aria-live="polite"`, `role="status"`, `aria-hidden` on decorative layers, visible focus rings, full keyboard navigation
   - **Do / Don't rules & Pre-Ship Checklist**
   - **Known Gaps**: everything tagged [U], plus anything you could not capture

2. `SKILL_NAME/references/design-tokens.md`: token table (light value, dark value, usage, provenance tag) and surface class recipes.

3. `SKILL_NAME/references/component-examples.md`: 4–6 complete, copy-paste-ready TSX implementations of the site's signature components, obeying every rule in SKILL.md.

## Component rules
One component per file, `"use client"` where interactive, `mounted` ref cleanup, `WebkitTapHighlightColor: "transparent"`, `touchAction: "manipulation"`.

## Scope
If PRIORITY = breadth: cover every component category with at least one pattern.
If PRIORITY = depth: choose the 4–6 most distinctive components and give exact timings and tolerances for each.

## Legal
Document tokens and patterns. Do not embed proprietary fonts, icons, logos, or images. Name the fonts and suggest licensed or open alternatives.

## Output format
Create real files in a folder named SKILL_NAME, with the structure above, and present them for download.

## Optional: DevTools data
(Paste output from `references/extraction-playbook.md` snippets here.)
```
