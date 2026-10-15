## 2024-07-09 - Accessible Close Buttons and Notifications
**Learning:** Found plain text `x` used as close buttons without screen reader labels (`aria-label`) and icon-only notification bells missing accessible names. This is a common pattern that makes navigation difficult for non-sighted users.
**Action:** Replace text-based `x` buttons with proper scalable icons from design systems (like `lucide-react`) and always attach `aria-label` attributes to any icon-only interactive elements to provide context for screen readers.
