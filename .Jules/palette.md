## 2024-08-06 - Replacing raw text 'x' with semantic SVG icons for accessibility
**Learning:** Using raw text characters like "x" for close buttons creates poor accessibility semantics because screen readers read it as the letter "X" instead of a close action. It also scales poorly visually across devices.
**Action:** Always use semantic SVG icons (like `<X />` from `lucide-react`) combined with an explicit `aria-label` attribute on icon-only control buttons to ensure consistent visual scaling and accurate screen reader announcements.
