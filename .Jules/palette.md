## 2024-05-20 - Language Switcher Accessibility
**Learning:** The custom language switcher dropdown component lacked ARIA attributes, making it difficult for screen readers to navigate as a list of options. Using native `<select>` isn't always possible due to styling, but we must implement the listbox pattern when creating custom dropdowns.
**Action:** Always add `role="listbox"`, `role="option"`, `aria-haspopup="listbox"`, `aria-expanded`, and `aria-selected` to custom select/dropdown components to ensure they behave semantically like native selects for assistive technologies.
