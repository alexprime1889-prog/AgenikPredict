## 2025-04-14 - Accessible Custom Dropdowns
**Learning:** Custom Vue select/dropdown components are not inherently accessible to screen readers unless the ARIA `listbox` pattern is explicitly enforced.
**Action:** When creating or modifying custom dropdowns, always ensure the container has `role="listbox"`, the toggle has `aria-haspopup="listbox"` and `aria-expanded`, and the individual options have `role="option"` and `aria-selected` to maintain screen reader compatibility.
