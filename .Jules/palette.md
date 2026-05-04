## 2024-05-04 - Missing ARIA Labels on Close Buttons
**Learning:** Found multiple instances of icon-only close buttons (×) missing `aria-label` attributes across different components, which causes accessibility issues for screen readers. Project convention is to use `:aria-label="$t('common.close')"`.
**Action:** Add `:aria-label="$t('common.close')"` to all icon-only close buttons (×) across the frontend application to improve accessibility.
