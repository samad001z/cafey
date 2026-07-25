## 2024-06-25 - Counter Cart Accessibility
**Learning:** Icon-only buttons for quantity controls and item deletion in the staff dashboard counter cart lack accessible names, making them invisible or unclear to screen readers.
**Action:** Adding `aria-label` attributes to the quantity modification (`Minus`, `Plus`) and deletion (`Trash2`) buttons ensures screen reader users can understand their purpose.
