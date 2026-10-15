## 2024-05-18 - Native Form Submission for Search/Entry Fields
**Learning:** Wrapping standalone inputs and their associated action buttons in a `<form>` element inherently provides native "Enter" key submission. This provides a significantly better keyboard experience than relying solely on button clicks without needing custom `onKeyDown` listeners.
**Action:** Always use semantic `<form>` tags for grouped input/button interactions (like manual table entry or search forms) across the application to support native keyboard submissions by default.
