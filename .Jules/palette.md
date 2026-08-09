## 2024-05-15 - Replace Raw Text Control Icons with Semantic SVG
**Learning:** Raw text characters like 'x' used for icon-only control buttons fail to communicate proper accessibility semantics to screen readers and often scale poorly visually compared to actual SVG icons.
**Action:** For icon-only control buttons (e.g., close buttons), strictly use semantic SVG icons (like `lucide-react`) combined with explicit `aria-label` attributes instead of raw text characters to ensure accessibility semantics and visual scaling.
