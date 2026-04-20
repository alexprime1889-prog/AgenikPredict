## 2025-04-14 - Widespread Missing ARIA on "×" Close Buttons
**Learning:** The app extensively uses icon-only close buttons with the "×" character across many components (modals, detail panels, file removal chips). These lacked accessible names, making them unreadable for screen readers. Additionally, ARIA labels must be localized using Vue-i18n (`$t('common.close')`) to maintain accessibility across the 12 supported languages.
**Action:** Always check any new "×" or icon-only buttons in Vue components for `:aria-label="$t('...')"` instead of static labels or omitting them completely.
