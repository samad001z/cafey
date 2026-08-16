## 2024-08-16 - Order Tracking Search Accessibility
**Learning:** Search inputs that are wrapped in a label with only an icon lack proper accessibility for screen readers. Furthermore, inputs meant for searching need native form submission to allow users to press 'Enter' to submit.
**Action:** Wrapped the order tracking search input in a form to allow native submission and added aria-label and type="search" to the input element for better screen reader accessibility and semantic meaning.
