## 2025-04-20 - Enforcing ARIA listbox pattern on custom dropdowns
**Learning:** Custom select/dropdown components in Vue need explicit ARIA roles to be accessible. A standard `div` acting as a dropdown menu won't be read correctly by screen readers without `role="listbox"` and its associated attributes.
**Action:** When implementing custom select menus, always apply the ARIA `listbox` pattern: `aria-haspopup="listbox"` and `aria-expanded` on the trigger button, `role="listbox"` on the dropdown container, and `role="option"` with `aria-selected` on each option.
