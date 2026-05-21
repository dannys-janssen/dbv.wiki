# Accessibility

dbv targets **WCAG 2.1 Level AA** and applies accessibility patterns across the login flow, browser shell, tabs, tree views, and modal dialogs.

## Current patterns

| Feature | Implementation |
|---|---|
| Skip link | Focusable `Skip to content` link on LoginPage and BrowserPage |
| Modal dialogs | `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, focus trap, focus restore |
| Alerts and status | Errors use `role="alert"`; status updates use `role="status"` / polite live regions |
| Tabs | `role="tablist"`, `role="tab"`, `aria-selected`, `role="tabpanel"` |
| Tree view | `role="tree"` and `role="treeitem"` with keyboard toggle support |
| Icon buttons | Symbol-only controls carry `aria-label` |
| Forms | Inputs use labels or `aria-label` |
| Semantic layout | `main`, `header`, `aside`, headings, and landmarks are used consistently |

## Notable UI areas

- The document tree supports keyboard expand/collapse
- Collection and browser dialogs trap focus while open
- Date/time controls in the form editor have explicit labels
- Loading states use `aria-busy`

## Related areas

- [[Internationalisation]]
- [[User Guide]]
