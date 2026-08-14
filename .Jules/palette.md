## 2024-05-24 - Accessible Control Icons
**Learning:** Using raw text characters like "x", "-" or "+" for control buttons fails to provide semantic meaning to screen readers and scales poorly visually. This pattern causes widespread accessibility issues in dynamic carts and admin panels.
**Action:** Always use semantic SVG icons (like lucide-react) combined with explicit aria-label attributes for icon-only buttons to ensure proper accessibility semantics and predictable visual scaling.
