## 2026-07-23 - Native Form Submission for Search
**Learning:** Wrapping search inputs in a `<form>` enables native "Enter" key submission, which is critical for keyboard accessibility and aligns with expected user behavior. The existing UI had an input and a button, but no form, so users had to manually click the button or tab to it to submit.
**Action:** Always wrap input and submit button pairs in a `<form>` and use `type="submit"` on the button when building search inputs or forms that require a button click to submit.
