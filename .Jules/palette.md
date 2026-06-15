## 2025-05-18 - Added ARIA labels to close buttons
**Learning:** Icon-only close buttons ('×' or '\u00D7') across various Vue components lacked screen reader accessibility.
**Action:** Adding `:aria-label="$t('common.close')"` standardizes accessibility across these repetitive close buttons while integrating neatly with the Vue i18n setup.
