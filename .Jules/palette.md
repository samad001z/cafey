
## 2024-05-24 - Form Submissions over Divs
**Learning:** React developers often wrap inputs and action buttons in `<div>` tags when building custom search bars or data-entry widgets (e.g. manual table number entry). While visually identical, this breaks native keyboard accessibility because users cannot press 'Enter' inside the input to trigger the action.
**Action:** Always refactor generic container `<div>` elements into `<form onSubmit={...}>` when they encapsulate an input and an action button, and ensure the button uses `type="submit"`. This restores expected web patterns and requires zero custom CSS.
