## 2024-06-24 - Accessibility pattern for icon-only close buttons
**Learning:** Found an accessibility issue pattern across multiple components where icon-only buttons (containing only '×' or '\u00D7') lacked ARIA labels, rendering them inaccessible to screen readers.
**Action:** Always add `:aria-label="$t('common.close')"` to icon-only close buttons by convention, avoiding reliance solely on visual symbols.
