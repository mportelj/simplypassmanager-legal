---
title: Passkeys
lang: en
translation_key: manual-passkeys
permalink: /en/manual/passkeys/
---

{% include language-switcher.html %}

# Passkeys

A passkey is a cryptographic credential linked to a compatible service.

## Initial setup

Enable SimplyPassManager as an Android credential provider from **Settings > Credential provider**.

## Create a passkey

1. Start the process from the service's security settings.
2. Select SimplyPassManager when Android shows available providers.
3. Unlock the vault if requested.
4. Confirm creation.

## Use a passkey

When a service requests a passkey, Android displays applicable credentials. Review the domain and username before selecting one.

## Delete or revoke

Deleting a passkey from SPM does not guarantee that the external service removes its public registration. Revoke it from the external account security settings as well.

## Recovery

Keep alternative methods such as recovery codes, email, phone, or a second device. A passkey stored with another provider is not automatically imported into SPM.

## Security

Do not approve unexpected requests. Passkeys protect against many phishing attacks, but always check the service requesting access.

---

{{ "/en/manual/autofill/" | relative_url }}

{{ "/en/manual/" | relative_url }}

{{ "/en/manual/totp/" | relative_url }}
