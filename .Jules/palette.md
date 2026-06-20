## 2024-05-18 - Search Input Forms
**Learning:** Search inputs that require a button click to search are often inaccessible or annoying for users who naturally press "Enter". Wrapping the input and button in a `<form>` enables native "Enter" key submission and improves accessibility semantics.
**Action:** Always wrap search input and button combinations in a `<form>` element instead of a generic `<div>`, and use `type="submit"` for the button.
