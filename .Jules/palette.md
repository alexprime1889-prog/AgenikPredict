## 2024-06-02 - Missing ARIA Labels for Icon-Only Buttons
**Learning:** In the AgenikPredict application, icon-only close/remove buttons (`×`) lack accessible labels. The `$t('common.remove')` locale key does not exist.
**Action:** Always add `:aria-label="$t('common.close')"` to icon-only close or remove buttons in the frontend, as it covers both interactions accurately using the existing locale files.
