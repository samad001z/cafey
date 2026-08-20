# Palette's Journal

## 2025-02-27 - Icon-only buttons lack ARIA labels
**Learning:** Found multiple instances where interactive quantity controls (`<button><Plus /></button>`) and search inputs relied purely on visual cues, making them inaccessible to screen readers.
**Action:** Always add explicit `aria-label` attributes to icon-only interactive elements and inputs that only have a visual icon label.
