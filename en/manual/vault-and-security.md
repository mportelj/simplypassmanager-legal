---
title: Vault and Security
lang: en
translation_key: manual-vault-security
permalink: /en/manual/vault-and-security/
---

{% include language-switcher.html %}

# Vault and Security

SimplyPassManager stores credentials and other sign-in information in an encrypted vault under the user's control.

## 1. What the vault is

The vault is the protected space where SimplyPassManager stores:

- usernames;
- passwords and PINs;
- websites and associated domains;
- linked Android applications;
- notes and custom fields;
- TOTP secrets;
- passkeys and associated information;
- categories and favorites;
- settings required to use credentials.

The working copy of the vault is stored in SimplyPassManager's private storage on the device.

While the vault is locked, its contents are not available to the interface or the autofill service.

## 2. The master password

The master password is the main key to the vault.

SimplyPassManager uses it to obtain the cryptographic material required to encrypt or decrypt the contents, but it:

- does not retain a readable copy;
- cannot display it later;
- cannot send it by email;
- cannot reconstruct it if it is forgotten;
- has no back door that can open the vault.

> **Essential warning:** if you forget the master password and cannot unlock the vault through another authorized method, you may permanently lose access to its contents.

## 3. Choosing a master password

Use a master password that is:

- long;
- unique;
- different from the passwords stored in the vault;
- difficult to guess;
- possible to retain securely.

Do not reuse the password for:

- your email account;
- your Google Account;
- your Microsoft account;
- a social network;
- an online store;
- any other account stored in SPM.

Do not share the master password or enter it into external websites or applications.

## 4. How the vault is protected

SimplyPassManager combines the master password with a random value and applies a key-derivation function.

The resulting key is used to encrypt the vault information and verify its integrity.

The application stores the information required to perform this process, but not a readable copy of the master password.

Encryption protects stored content, but overall security also depends on:

- the strength of the master password;
- device protection;
- the Android screen lock;
- system updates;
- installed applications;
- available backups;
- user decisions.

## 5. Locking the vault

You can lock the vault immediately by using the lock icon on the main screen.

You can also configure automatic locking from **Settings**.

When the vault is locked:

- entries are no longer visible;
- autofill no longer has access to credentials;
- protected operations require new authentication;
- the user must unlock the vault again.

Choose an automatic lock period appropriate for how the device is used.

## 6. Unlocking the vault

The vault can be unlocked with:

- the master password;
- strong biometric authentication, when available and correctly configured.

The master password remains the primary method. Biometrics make daily access easier, but do not replace the need to retain the master password.

## 7. Biometric authentication

SimplyPassManager uses the biometric mechanisms provided by Android.

The biometric check is performed by the operating system. SimplyPassManager does not receive or store:

- fingerprint images;
- facial images;
- biometric templates;
- copies of the original biometric information.

To enable biometrics:

1. Unlock the vault with the master password.
2. Open **Settings**.
3. Enable **Biometric unlock**.
4. Enter the master password when requested.
5. Complete Android biometric authentication.

## 8. Changes to device biometrics

Android may invalidate protected biometric access when:

- a fingerprint is added;
- a fingerprint is removed;
- the screen-lock method changes;
- biometric settings are reset;
- the system determines that the protected key is no longer valid.

If this happens:

1. Unlock the vault with the master password.
2. Open **Settings**.
3. Disable and enable biometric unlock again.
4. Complete Android authentication again.

## 9. Local vault and backups

It is important to distinguish between three elements:

### Local vault

This is the working copy stored in SimplyPassManager's private storage.

Android may remove it when:

- the application is uninstalled;
- the application's data is cleared;
- the device is reset;
- the phone is lost or damaged.

### Encrypted local backup

This is a file created by the user and stored in a selected location.

The user must retain:

- the file;
- the password used to protect it;
- access to the folder or device where it was stored.

### Encrypted cloud backup

This is the copy maintained by SPM in Google Drive or OneDrive when one of those providers is configured.

The external account, connection, authorization, and provider availability also affect access to the backup.

## 10. Before uninstalling or changing devices

Before uninstalling SimplyPassManager, clearing its data, or changing phones:

1. Create a recent encrypted backup.
2. Check its date and time.
3. Confirm where it is stored.
4. Retain the password required to restore it.
5. Verify access to the relevant Google or Microsoft account, when applicable.
6. Retain recovery methods for important accounts.

Do not uninstall the application based only on the assumption that a backup should exist.

## 11. Information not to send to support

Do not send by email or through public forms:

- the master password;
- real account passwords;
- TOTP secrets;
- recovery codes;
- private keys;
- authentication tokens;
- unprotected vault files;
- screenshots showing real credentials.

SimplyPassManager does not need this information to investigate a general issue.

## 12. Basic recommendations

- Keep Android up to date.
- Use a secure screen lock.
- Avoid installing applications from unknown sources.
- Lock the vault when it is not required.
- Keep more than one backup when the information is especially important.
- Check the date of the latest backup periodically.
- Store recovery codes outside the vault when necessary.
- Do not approve access requests that you do not recognize.

---

{{ "/en/manual/getting-started/" | relative_url }}

{{ "/en/manual/" | relative_url }}

{{ "/en/manual/entries/" | relative_url }}
