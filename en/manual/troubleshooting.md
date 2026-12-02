---
title: Troubleshooting
lang: en
translation_key: manual-troubleshooting
permalink: /en/manual/troubleshooting/
---

{% include language-switcher.html %}

# Troubleshooting

## I cannot unlock the vault

Check keyboard language, capitalization, and spaces. Try the complete master password. SPM cannot reconstruct a forgotten password.

## Autofill does not appear

Check that SPM is the Android provider, the vault is unlocked, and the domain or application is linked. Also review Chrome or Edge settings.

## Chrome does not use SPM

Select **Autofill using another service** in Chrome. SPM displays a notice when it detects that this step is missing.

## Edge does not retain the change

Keep Edge updated. Check that SPM remains the Android provider. If the option returns to Microsoft password management, report it through **Edge Help and feedback**.

## TOTP is incorrect

Enable automatic date and time and check that the secret belongs to the correct account.

## Biometrics stopped working

Unlock with the master password and enable biometrics again from Settings.

## I cannot find a backup

Review the account, folder, provider, and date. Do not remove the current installation until a restorable backup has been verified.

## Before requesting help

Record the SPM version, Android version, device, and reproduction steps. Do not send passwords, TOTP secrets, recovery codes, or unprotected vaults.

---

{{ "/en/manual/backup-and-restore/" | relative_url }}

{{ "/en/manual/" | relative_url }}

{{ "/en/manual/" | relative_url }}
