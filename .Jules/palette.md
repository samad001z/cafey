## 2024-07-15 - Native form submission for Search Inputs
**Learning:** Wrapping search inputs and their corresponding buttons in a `<form>` element enables native 'Enter' key submission, drastically improving keyboard accessibility and user flow without requiring custom event listeners for key presses.
**Action:** Always wrap inputs that require an action button (like 'Search', 'Track', 'Submit') in a form and use `type="submit"` on the button.
