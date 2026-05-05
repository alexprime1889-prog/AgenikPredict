## 2025-05-18 - Missing ARIA Labels on Icon-only Close/Remove Buttons
**Learning:** Found a widespread pattern where icon-only buttons (like "×" for closing modals, panels, or removing files/URLs) are missing ARIA labels, making them inaccessible to screen readers.
**Action:** When creating or modifying components with icon-only actions, ensure an appropriate ARIA label is included, specifically using the project's standard localization: `:aria-label="$t('common.close')"`.
