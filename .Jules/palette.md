## 2024-05-12 - [Missing ARIA Labels on Icon-only Close Buttons]
**Learning:** Discovered a consistent pattern across multiple Vue components where modal and panel close buttons use icon text (like '×' or SVG icons) without any aria-label. This makes these essential navigation controls completely invisible to screen readers.
**Action:** Add :aria-label="$t('common.close')" to all icon-only close buttons to ensure full accessibility and proper localization.
