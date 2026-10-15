## 2024-08-17 - Icon-only buttons accessibility and scaling
**Learning:** Found that a close button was using a raw text "x" character without an ARIA label. Raw characters scale poorly visually compared to SVG icons and provide no semantic meaning to screen readers when used as interactive controls.
**Action:** Always replace raw text characters used as controls with semantic SVG icons (e.g., from `lucide-react`) and add explicit `aria-label` attributes to ensure both visual consistency and accessibility semantics.
