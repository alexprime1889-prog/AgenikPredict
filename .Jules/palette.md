## 2024-06-18 - Missing ARIA Labels on Icon-Only Buttons
**Learning:** Found multiple instances of icon-only buttons (using `×` or `\u00D7`) lacking ARIA labels across the application, significantly impacting screen reader accessibility. By project convention, `common.close` is used as a fallback for both close and remove actions since `common.remove` is not defined in the locale files.
**Action:** Always verify icon-only buttons have an `aria-label` or `:aria-label` attribute, specifically using `:aria-label="$t('common.close')"` for localized accessibility where appropriate.
