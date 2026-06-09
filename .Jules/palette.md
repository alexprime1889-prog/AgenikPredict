## 2024-06-09 - Accessible Icon-Only Buttons
**Learning:** Found an accessibility anti-pattern where icon-only close/remove buttons (using '×' or '\u00D7') lack aria-labels, making them inaccessible to screen readers. Additionally, the locale key 'common.remove' does not exist in this project.
**Action:** Always add `:aria-label="$t('common.close')"` to all icon-only close or remove buttons in Vue components to ensure screen reader compatibility, falling back to 'common.close' for removal actions.
