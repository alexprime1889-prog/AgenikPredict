## 2025-05-26 - Missing ARIA Labels on Icon-only Close Buttons
**Learning:** Found a widespread accessibility issue where icon-only buttons (like those with `×` or `\u00D7` symbols) lack ARIA labels, making them invisible or unclear to screen readers.
**Action:** Applied `:aria-label="$t('common.close')"` to all occurrences of these close buttons across major frontend components to ensure full keyboard and screen reader accessibility, using the standard i18n key instead of hardcoded strings.
