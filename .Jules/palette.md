## 2024-05-02 - Missing ARIA Labels on Icon-only Close Buttons
**Learning:** Found a recurring accessibility issue where icon-only close buttons (using '×' or '\u00D7') across multiple Vue components lacked `aria-label`s, making them unreadable to screen readers.
**Action:** Always ensure that icon-only buttons include an `aria-label` describing their function. In this project, the convention is to use `:aria-label="$t('common.close')"`.
