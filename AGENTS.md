# Agent instructions

Read README.md before making changes. Keep maintainer instructions and new operational messages in English.


## English source language and translation gates (where applicable)

- English is the authoritative source language for interface messages, keys,
  message structure and interpolation parameters. Define new messages in the
  English catalog first. French and every other supported language override that
  base; English must never derive its keys or types from a translated catalog.
- Reuse the project's internationalization library. Keep translations in locale
  resources, including errors, progress messages, plurals and accessible names.
  Select the user's language independently of the source language. Preserve
  existing localized URLs, user preferences and untranslated operational data.
- English is the runtime fallback when a translation cannot be loaded. Validate
  the raw locale resources before fallback or merging, so this safety mechanism
  cannot hide missing translations in tests.
- In every existing CI for a localized interface, run a blocking translation
  check against the English source and every supported locale. Reject missing
  or unknown keys, empty/whitespace-only values, invalid message structures,
  missing required plural forms and mismatched interpolation parameters.
  Check referenced interface keys against the source catalog as well.
- Test the actual English fallback and locale override behavior. Prove the gate
  fails by removing a translation in a disposable test fixture. Warnings alone,
  ignored exit codes and checks that silently skip a supported locale are not
  sufficient. Keep the gate in the normal pull-request CI path.
- When adding a locale, register it with the runtime and the same completeness
  checks. Shared brand names and identical legitimate translations are allowed;
  copying English into a missing translation merely to pass CI is not a fix.
- Projects without localized interfaces do not need artificial catalogs or CI
  jobs. Apply this policy when such an interface is introduced.
