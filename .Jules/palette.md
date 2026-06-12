## 2026-06-12 - Standardized Aria-Labels for Close/Remove actions
**Learning:** By project convention, icon-only close or remove buttons (e.g., '×') use `:aria-label="$t('common.close')"` for screen reader accessibility, as `common.remove` is not defined in the existing locale files.
**Action:** When adding accessibility to remove or close buttons across components (e.g. file remove, node close), always use `common.close` from the i18n store instead of creating custom translations.
