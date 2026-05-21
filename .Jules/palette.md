## 2025-05-21 - Added aria-labels to icon-only close buttons
**Learning:** Icon-only close buttons like '×' lacked aria-labels, making them inaccessible to screen readers. We need to follow project conventions and add `:aria-label="$t('common.close')"` to these buttons for accessibility and translation support.
**Action:** Found all instances of '×' close buttons and added the required `:aria-label="$t('common.close')"` attribute, using the existing i18n translation key.
