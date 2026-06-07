## 2026-06-07 - Dynamic ARIA Labels in Lists
**Learning:** Icon-only actions in lists or carts (like decrease, increase, and delete) are meaningless to screen readers when multiple items exist. These buttons need contextual aria-labels incorporating the specific item's name to provide robust accessibility.
**Action:** Always interpolate the specific item identifier (e.g., item.name) into aria-label attributes for icon-only list/cart actions.
