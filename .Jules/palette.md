## 2024-07-11 - Missing ARIA labels on Icon-only Cart Buttons
**Learning:** Counter cart quantity controls (plus, minus, trash) in the Staff Dashboard lacked accessible labels, making it impossible for screen reader users to identify which item they are modifying or deleting.
**Action:** Added dynamic `aria-label`s to the icon-only buttons in `src/pages/staff/Dashboard.jsx` using the item name (e.g., `aria-label="Decrease quantity for ${item.name}"`) to ensure clear accessibility context.
