## 2024-06-10 - Add ARIA Labels to Icon-Only Close Buttons
**Learning:** Found that numerous close ("×") and remove buttons across multiple Vue components lacked descriptive labels, making them inaccessible to screen readers. We must ensure icon-only buttons always have an accessible name.
**Action:** Use `:aria-label="$t('common.close')"` on icon-only buttons (like `×` or `\u00D7`) to ensure they are properly announced by screen readers while supporting localization, following the project's convention.
