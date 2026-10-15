## 2024-06-10 - Button Accessibility in Admin Dashboard
**Learning:** Found raw strings ("x") used for dismiss actions and icon-only buttons (bell icon) without text alternatives in the admin dashboard, creating poor screen reader experiences.
**Action:** Always verify icon-only buttons have descriptive `aria-label`s and replace visual character hacks (like "x") with proper semantic icons to ensure cross-platform consistency and screen-reader accessibility.
