## 2025-05-16 - Add ARIA Labels to Icon-Only Buttons
**Learning:** Found multiple icon-only close/remove buttons ("×") across `.vue` components missing `aria-label` attributes. This breaks accessibility for screen reader users, who will just hear "button" or a confused interpretation of the multiplication sign.
**Action:** Adding `:aria-label="$t('common.close')"` to these close buttons, and adding `common.remove` to `en.json` (and applying `:aria-label="$t('common.remove')"` where appropriate, e.g., file removals).
