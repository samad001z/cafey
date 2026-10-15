## 2026-05-22 - Missing ARIA Labels on Icon-Only Buttons
**Learning:** Found critical accessibility gaps in the staff dashboard's counter cart where icon-only buttons for quantity adjustments (Minus/Plus) and item removal (Trash2) lacked screen reader context, making the cart unusable for visually impaired staff members.
**Action:** Always ensure icon-only control buttons, especially within interactive lists like shopping carts, include descriptive `aria-label` attributes that provide context about the specific item being modified (e.g., 'Increase quantity for Coffee').
