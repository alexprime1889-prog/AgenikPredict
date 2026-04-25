## 2024-05-18 - Missing ARIA labels on close buttons
**Learning:** Discovered a consistent pattern across multiple components where icon-only close buttons (using `×`, `✕`, or `x`) lacked `aria-label` attributes for screen readers, which is necessary for accessibility and translation support.
**Action:** Add `:aria-label="$t('common.close')"` to all icon-only close buttons in the future to ensure screen reader accessibility.
