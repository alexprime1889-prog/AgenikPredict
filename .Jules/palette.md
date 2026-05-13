
## 2024-05-13 - Icon-only Close Buttons Missing Context
**Learning:** Found an accessibility issue pattern specific to this app's components: icon-only close buttons (using '×' or '\u00D7') consistently lacked ARIA labels across multiple Vue components (`GraphPanel`, `HistoryDatabase`, `Step1GraphBuild`, `Step2EnvSetup`, `Home`, `Process`). Because the app uses `vue-i18n` for localization, hardcoding `aria-label="Close"` would bypass translation for screen reader users.
**Action:** When adding accessibility to elements in localized Vue applications, always use the `i18n` translation function (e.g., `:aria-label="$t('common.close')"`) to ensure screen readers provide correct semantic meaning in the user's selected language.
