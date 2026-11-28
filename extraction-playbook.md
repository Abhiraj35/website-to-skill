# Extraction Playbook

## A. What can usually be fetched without a browser
- HTML (structure, class names, inline styles, `<link rel=stylesheet>`, `<link rel=preload as=font>`)
- Linked CSS files: custom properties, `@font-face`, `@keyframes`, `transition`, shadows, gradients, radii
- JS bundles (sometimes): spring configs (`stiffness`, `damping`, `mass`), easing arrays, durations

## B. What usually cannot be fetched without a browser
- Computed styles, resolved `var()` chains
- Hover / focus / active states triggered by JS
- Dark mode if toggled by script or only applied after hydration
- Real animation frames and timing

When B matters, ask the user to run the snippets below in DevTools and paste the output.

## C. Extraction checklist
1. **Theme mechanism**: `.dark` on `<html>`, `[data-theme]`, or `prefers-color-scheme`
2. **Custom properties** in `:root` and the dark selector
3. **Surfaces**: backgrounds, gradients, inset highlights, border colors, elevation shadows
4. **Radii** and **spacing** constants; component heights/paddings
5. **Fonts**: families, weights, `font-feature-settings`, `font-variant-numeric`
6. **Type scale**: size / line-height / letter-spacing
7. **Motion**: `transition` shorthands, `@keyframes`, easing curves, JS spring params
8. **Components**: DOM structure and state classes for buttons, inputs, tabs, modals, toasts, tables/cards
9. **Accessibility**: focus ring style, `aria-*` usage, reduced-motion media queries

## D. DevTools console snippets

### 1. CSS variables grouped by selector (light + dark)
```js
const out = {};
for (const sheet of document.styleSheets) {
  let rules; try { rules = sheet.cssRules } catch { continue }
  for (const r of rules) {
    if (!r.style || !/(:root|\.dark|\[data-theme|html)/.test(r.selectorText || '')) continue;
    for (const p of r.style) if (p.startsWith('--'))
      ((out[r.selectorText] ??= {})[p] = r.style.getPropertyValue(p).trim());
  }
}
copy(JSON.stringify(out, null, 2)); console.log('copied');
```

### 2. Computed styles of an element (change the selector)
```js
const el = document.querySelector('button');
const cs = getComputedStyle(el);
const keys = ['background','backgroundImage','color','border','borderRadius','boxShadow',
  'fontFamily','fontSize','fontWeight','lineHeight','letterSpacing','fontVariantNumeric',
  'padding','height','transition','transitionTimingFunction','outline'];
copy(JSON.stringify(Object.fromEntries(keys.map(k => [k, cs[k]])), null, 2));
```

### 3. All transitions, animations, keyframes in use
```js
const t = new Set(), k = {};
document.querySelectorAll('*').forEach(e => {
  const c = getComputedStyle(e);
  if (c.transitionDuration !== '0s') t.add(`${c.transitionProperty} | ${c.transitionDuration} | ${c.transitionTimingFunction}`);
});
for (const s of document.styleSheets) { try { for (const r of s.cssRules) if (r.type === 7) k[r.name] = r.cssText } catch {} }
copy(JSON.stringify({ transitions: [...t], keyframes: k }, null, 2));
```

### 4. Fonts actually loaded
```js
copy(JSON.stringify([...document.fonts].map(f => ({ family: f.family, weight: f.weight, style: f.style, status: f.status })), null, 2));
```

### 5. Dark-mode diff (run once in light, toggle theme, run again, compare)
```js
const root = getComputedStyle(document.documentElement);
const names = [...document.styleSheets].flatMap(s => { try { return [...s.cssRules] } catch { return [] } })
  .flatMap(r => r.style ? [...r.style].filter(p => p.startsWith('--')) : []);
copy(JSON.stringify(Object.fromEntries([...new Set(names)].map(n => [n, root.getPropertyValue(n).trim()])), null, 2));
```

### 6. Reduced-motion rules present?
```js
copy(JSON.stringify([...document.styleSheets].flatMap(s => { try { return [...s.cssRules] } catch { return [] } })
  .filter(r => r.media && /prefers-reduced-motion/.test(r.media.mediaText)).map(r => r.cssText)));
```

For spring values: DevTools → Sources → search bundles for `stiffness`, `damping`, `cubic-bezier`, `duration:`.
