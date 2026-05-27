## 2026-05-27 - Added ARIA Labels to Icon-Only Close Buttons
**Learning:** Found a recurring accessibility issue pattern in the app's components where icon-only "close" or "remove" buttons using the '×' or '\u00D7' symbol lacked ARIA labels, making them inaccessible to screen readers.
**Action:** Always add `:aria-label="$t('common.close')"` to icon-only close/remove buttons across Vue components. Note that `common.close` should be used for both closing modals and removing items, as `common.remove` is not defined in the application's existing locale files.
