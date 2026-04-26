## 2024-05-18 - Missing ARIA labels on close buttons
**Learning:** Icon-only close buttons ("×") across multiple Vue components lack `aria-label` attributes, making them inaccessible to screen readers. Following the project convention, these should use `:aria-label="$t('common.close')"`.
**Action:** Add `:aria-label="$t('common.close')"` to all icon-only close buttons in Vue components.
