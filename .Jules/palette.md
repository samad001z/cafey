## 2024-05-24 - Semantic Icon for Close Buttons
**Learning:** Using raw text characters like "x" for close buttons lacks semantic meaning for screen readers and doesn't scale well visually across different devices. Using semantic SVG icons (like from lucide-react) combined with explicit `aria-label` attributes ensures accessibility semantics and visual scaling.
**Action:** Always use `<X />` with `aria-label="Close panel"` instead of an "x" character.
