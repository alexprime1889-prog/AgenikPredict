## 2026-05-07 - Missing ARIA Labels on Close Buttons
**Learning:** This app frequently uses '×' and '\u00D7' text inside buttons to indicate 'close' or 'remove' actions (e.g., file chips, modal close buttons), but these icon-only buttons lacked accessible names, making them unreadable or confusing to screen reader users.
**Action:** Consistently apply `:aria-label="$t('common.close')"` to all standalone '×' or '\u00D7' button elements in Vue components to ensure correct screen reader announcements and localization.
