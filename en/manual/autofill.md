---
title: Autofill
lang: en
translation_key: manual-autofill
permalink: /en/manual/autofill/
---

{% include language-switcher.html %}

# Autofill

SimplyPassManager can complete sign-in forms in compatible applications and browsers.

## Android autofill provider

1. Open **Settings > Autofill provider**.
2. Tap **Configure autofill**.
3. Select SimplyPassManager as the Android provider.
4. Return to SPM.

The autofill provider completes traditional forms. The credential provider also handles modern password and passkey requests. Configure both for broader compatibility.

## Chrome

Chrome requires **Autofill using another service** to be selected. SPM checks Chrome's state and displays a notice only when this step is missing.

## Microsoft Edge

Edge may require additional setup. From **Settings > Autofill provider**, tap **Configure Edge** and read the notice before continuing. Some versions may show a dialog that incorrectly refers to Chrome or may not retain the selection. That behavior belongs to Edge.

## Use a credential

1. Open the website or application.
2. Tap the username or password field.
3. Review the displayed domain or application.
4. Select the correct entry.
5. Unlock the vault if requested.

## Associations

SPM compares the domain or application package with stored associations. Link only destinations that you recognize.

## If no suggestion appears

- Check that SPM remains the selected provider.
- Unlock the vault.
- Review Chrome or Edge settings.
- Check linked domains and applications.
- Close and reopen the form.

---

{{ "/en/manual/entries/" | relative_url }}

{{ "/en/manual/" | relative_url }}

{{ "/en/manual/passkeys/" | relative_url }}
