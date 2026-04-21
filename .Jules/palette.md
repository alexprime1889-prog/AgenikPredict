## 2026-04-21 - Adding ARIA labels to close buttons
**Learning:** Found several icon-only close buttons lacking ARIA labels, causing accessibility issues for screen readers. Using the existing vue-i18n instance resolves this locally.
**Action:** Always verify icon-only buttons include an `aria-label` utilizing `$t('common.close')` for accessibility and consistent localization.
