## 2023-10-18 - Native Form Submission for Inputs
**Learning:** Users naturally press "Enter" after typing into single-input fields (like a table number), but a plain `div` wrapper and button won't capture this.
**Action:** Always wrap inputs that require a button click to submit in a `<form>` element and use `type="submit"` on the action button to enable native keyboard submission.
