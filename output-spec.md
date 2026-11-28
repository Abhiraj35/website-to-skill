# Output Spec: structure of the generated skill

```
<SKILL_NAME>/
├── SKILL.md
└── references/
    ├── design-tokens.md
    └── component-examples.md
```

## SKILL.md

Frontmatter: `name` (kebab-case) and `description` stating what it does AND explicit triggers
(component types, "premium/tactile" wording, framework names). Make it slightly pushy.

Sections, in order:

1. **Core Philosophy**: 3–5 non-negotiable laws observed on the site (layout stability, motion
   interruptibility, contrast/accessibility, responsive density, ...). Each law cites evidence.
2. **Tech Stack & Component Template**: target stack; single-file template with module-scope
   constants, exported types, `className` passed last via a merge helper.
3. **Design Tokens (`:root` + `.dark`)**: complete copy-pasteable CSS custom properties:
   surfaces, ink/text hierarchy, borders/hairlines, highlights/shadows, accents, semantic states.
   Components reference tokens only; no hardcoded colors.
4. **Material & Surface System**: named utility classes (`.mat-*`) reproducing exact gradients,
   inset specular highlights, borders, elevation shadows.
5. **Typography & Spacing**: families (names + licensing note), weights, scale
   (size / line-height / tracking), `tabular-nums` usage, radii, component height/padding constants.
6. **Animation & Motion System**: module-scope presets, a table mapping interaction → preset,
   rules: `initial={false}`, `prefers-reduced-motion` instant fallback, no layout shift.
7. **Component Patterns**: grouped by user moment (actions, inputs, navigation, overlays, data,
   feedback) with numeric timings, tolerances, DOM structure, TSX.
8. **Accessibility Contract**: `useReducedMotion()`, `aria-live="polite"`, `role="status"`,
   `aria-hidden` on decorative layers, visible focus rings, full keyboard navigation.
9. **Do / Don't & Pre-Ship Checklist**.
10. **Known Gaps**: every [U] value and anything not captured.

## references/design-tokens.md
Table columns: `Token | Light | Dark | Usage | Provenance`. Then the surface class recipes.

## references/component-examples.md
4–6 complete TSX components. Each one:
- own file block, `"use client"` if interactive
- module-scope constants and exported prop types
- `mounted` ref cleanup for timers/listeners
- `style={{ WebkitTapHighlightColor: "transparent", touchAction: "manipulation" }}` on interactive roots
- `useReducedMotion()` honored with instant fallback
- `className` passed last
- no layout shift between states (reserve dimensions)

## Provenance tags
`[E]` extracted, `[I]` inferred (state evidence), `[U]` unverified. Required on every numeric value
and token in the references; summarize [U] items in Known Gaps.
