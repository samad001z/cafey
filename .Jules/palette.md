## 2024-07-09 - Enter Key Form Submission Pattern
**Learning:** Found that custom search/input blocks with manual submit buttons break expected keyboard navigation, as users often expect hitting 'Enter' to submit the value. Wrapping these custom components in standard `<form>` tags natively brings this behavior back for free.
**Action:** Always prefer wrapping input-button pairs in a semantic form element rather than solely relying on `onClick` events for the button, even if it feels like just a layout wrapper.
