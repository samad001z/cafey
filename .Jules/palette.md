## 2024-05-19 - Dynamic ARIA Labels in Cart Context
**Learning:** When using generic icon buttons like Plus, Minus, and Trash within repeated list items (like a cart), static aria-labels (e.g., "Decrease quantity") leave screen reader users without context of *which* item is being modified.
**Action:** Always interpolate the specific item name into the aria-label (e.g., `aria-label={"Decrease quantity of " + item.name}`) when the visual context relies entirely on layout proximity.
