# Accessibility

dbv targets **WCAG 2.1 Level AA** conformance.

## Features

### Keyboard navigation

| Feature | Implementation |
|---|---|
| Skip to main content | Visible-on-focus skip link at top of every page |
| Sidebar tree | Arrow keys to navigate, Enter to expand/open |
| Tab bar | `role="tablist"` with arrow-key navigation per ARIA authoring practices |
| All modals | Focus is trapped inside; Escape closes; focus returns to opener on close |
| All interactive elements | Reachable and operable via Tab / Enter / Space |

### Screen reader support

- All icon-only buttons have `aria-label`
- Modals use `role="dialog"` with `aria-modal="true"` and `aria-labelledby`
- Form fields have explicit `<label>` elements linked via `htmlFor` / `id`
- Live regions (`aria-live="polite"`) announce dynamic status updates (loading, errors, success)
- The sidebar tree uses `role="tree"` / `role="treeitem"` with `aria-expanded`
- Tab panels use `role="tablist"` / `role="tab"` / `role="tabpanel"` with `aria-selected` and `aria-controls`
- Language selector has `aria-label` with the current locale

### Colour and contrast

- All text meets the 4.5:1 contrast ratio requirement (AA) in both light and dark themes
- Focus indicators are visible at 3:1 contrast against adjacent colours

### Reduced motion

`@media (prefers-reduced-motion: reduce)` disables all CSS transitions and animations.

### Internationalisation and accessibility

All accessibility-related strings (skip link, ARIA labels) are translated into all 12 supported languages via the `a11y` i18n namespace key.

## Testing

Manual testing with:
- **VoiceOver** (macOS / iOS)
- **NVDA** (Windows)
- **Keyboard-only** navigation (no mouse)

Automated checks with **axe-core** (via browser DevTools extension) on all major pages.

## Reporting issues

If you encounter an accessibility barrier, please [open an issue](https://github.com/dannys-janssen/dbv/issues) and label it `accessibility`.
