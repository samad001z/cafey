## 2024-07-10 - Dashboard Counter Cart Accessibility
**Learning:** Icon-only buttons used for cart quantity adjustments (`Minus`, `Plus`, `Trash2`) lacked aria-labels, making them indistinguishable for screen reader users on the dashboard.
**Action:** Always provide dynamically generated aria-labels (e.g., `aria-label={"Decrease quantity for " + item.name}`) to give specific context to the screen reader when iterating over list items.
