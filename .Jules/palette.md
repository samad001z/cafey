## 2024-05-24 - Search Input Form Wrap
**Learning:** Users naturally press the 'Enter' key to submit search fields, but inputs paired with simple `type="button"` buttons fail to capture this behavior natively, breaking expectations.
**Action:** Always wrap search inputs and their corresponding action buttons in a `<form>` tag and use `type="submit"`. This gives us native keyboard submission out-of-the-box and provides better context for assistive tech.
