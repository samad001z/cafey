## 2024-06-25 - Empty State Cart Action
**Learning:** Cart panels lacked an easy way to abandon an order, forcing users to click "-" on every item or refresh the page. This is particularly problematic for long exploratory orders. By providing a clear cart function near the header when items exist, we enable safe destructive actions with immediate feedback.
**Action:** Added a `Trash2` clear cart button with proper `aria-label` and visual hierarchy to `MenuOrder.jsx` cart header. Only shows when `cartItems.length > 0` to preserve clean UI during empty states.
