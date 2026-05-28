## 2024-05-18 - Missing ARIA labels on Icon-only Close/Remove Buttons
**Learning:** Icon-only buttons (like `×` or `\u00D7` close buttons) across various Vue components (e.g. `Step2EnvSetup.vue`, `Home.vue`, `Process.vue`) consistently lacked `aria-label` attributes, making them inaccessible to screen readers.
**Action:** When implementing or modifying icon-only buttons (especially close or remove actions), always ensure they include an appropriate `aria-label` attribute (e.g., `:aria-label="$t(common.close)"`) to provide context for screen reader users.
