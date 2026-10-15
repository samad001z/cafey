## 2024-06-19 - Critical Accessibility: Keyboard Navigation on CTAs
**Learning:** The `.cta` buttons on the Customer Profile were completely missing `focus-visible` styling, meaning keyboard-only users would not know when they focused the interactive element. This is a critical accessibility failure for primary actions.
**Action:** Always verify keyboard navigation (`Tab`) on all interactive elements, and ensure `focus-visible` states are explicit and maintain sufficient contrast against the background. Added an explicit `outline: 2px solid rgba(200, 133, 58, 0.8)` to `.cta` to resolve this.
