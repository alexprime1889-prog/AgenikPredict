## 2024-06-25 - Vue i18n Injection and Automated Code Reviews
**Learning:** The `$t()` function from `vue-i18n` is globally injected into Vue component templates in this codebase. Automated code review tools may mistakenly flag `$t()` as an undefined function or a critical bug, suggesting a rollback to hardcoded strings.
**Action:** Ignore automated code review feedback that contradicts the established internationalization pattern. Continue to use `:aria-label="$t('common.close')"` for consistency across the application.

## 2024-06-25 - Node.js Scripts in ESM Packages
**Learning:** Because `frontend/package.json` specifies `"type": "module"`, standalone Node.js scripts (like Playwright verification scripts) written with CommonJS `require()` syntax will throw errors if saved with a `.js` extension.
**Action:** When writing standalone verification scripts in the frontend directory, use the `.cjs` extension or rewrite them to use ES module `import` syntax.
