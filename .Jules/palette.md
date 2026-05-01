## 2024-05-01 - Add ARIA labels to close buttons
**Learning:** Found multiple instances of icon-only close buttons (using "×") across the application without `aria-label`s. This is a common accessibility issue that prevents screen readers from announcing the purpose of the button to visually impaired users.
**Action:** Added `:aria-label="$t('common.close')"` to all icon-only close buttons in `.vue` components to ensure they are accessible and leverage the existing i18n localization system.
