## 2026-06-17 - Add ARIA Labels to Icon-Only Close Buttons
**Learning:** Found an accessibility issue pattern specific to this app's components where many modal and item "close" or "remove" buttons use only the symbol '×' or '\u00D7' and lack an `aria-label`. This makes it unreadable for screen readers. Since the app uses `vue-i18n` for localization, `:aria-label="$t('common.close')"` is required.
**Action:** Always add an explicit `:aria-label` attribute (localized if possible) to any icon-only interactive element.
