---
title: TOTP Codes and Two-Step Verification
lang: en
translation_key: manual-totp
permalink: /en/manual/totp/
---

{% include language-switcher.html %}

# TOTP Codes and Two-Step Verification

TOTP codes change periodically and are calculated from a secret shared with the service.

## Add TOTP

Enter a compatible secret manually or scan the setup QR code supplied by the service. Check the account name and issuer before saving.

## Use the code

Open the entry and view the temporary code. It may also be available during a compatible flow. Codes depend on the device time being correct.

## Recovery

Keep the recovery codes supplied by the service. Do not rely only on the vault TOTP to recover an important account.

## Difference from SMS

TOTP and SMS are different methods. A passkey QR code is not necessarily a TOTP setup code.

## Security

Do not share the TOTP secret or temporary codes. If exposure is suspected, disable and configure two-step verification again through the service.

---

{{ "/en/manual/passkeys/" | relative_url }}

{{ "/en/manual/" | relative_url }}

{{ "/en/manual/backup-and-restore/" | relative_url }}
