## 2024-05-31 - Missing ARIA Labels on Close Buttons
**Learning:** Found a pattern where multiple components (Home, Process, GraphPanel, Step1, Step2, HistoryDatabase) use raw "×" characters for close/remove actions without screen reader labels. Additionally, locale files lack a "common.remove" key, requiring the use of "common.close" for all removal actions.
**Action:** Consistently apply `:aria-label="$t('common.close')"` to all icon-only buttons, and use the "close" translation key even for "remove" context unless a new key is added.
