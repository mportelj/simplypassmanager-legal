---
title: Getting Started with SimplyPassManager
lang: en
translation_key: manual-getting-started
permalink: /en/manual/getting-started/
---

{% include language-switcher.html %}

# Getting Started with SimplyPassManager

This guide summarizes the first decisions and recommended settings for using SimplyPassManager.

## 1. Before you begin

SimplyPassManager stores passwords, passkeys, TOTP codes, and other sign-in information in an encrypted vault.

The local vault is the working copy stored in the application's private storage.

> **Important:** Android removes an application's private data when the application is uninstalled. Keep an up-to-date encrypted backup before uninstalling SimplyPassManager, clearing its data, or changing devices.

## 2. Select the language

During initial setup:

1. Select the language.
2. Tap **Continue**.
3. Read the security notice.
4. Tap **I understand. Continue**.

The language can be changed later from **Settings**.

## 3. Create a vault

If you are using SimplyPassManager for the first time:

1. Tap **Create new vault**.
2. Enter a long and unique master password.
3. Enter the master password again.
4. Complete vault creation.

You can also recover an existing vault from a compatible Google Drive, OneDrive, or local backup.

## 4. Protect the master password

The master password is the main key to the vault.

SimplyPassManager:

- does not store a readable copy of the master password;
- cannot display or reconstruct it;
- cannot open the vault if the information required to decrypt it is lost.

Use a long, unique master password that you can keep securely.

Do not confuse:

- the vault master password;
- the account passwords stored in entries;
- the password used to protect an exported local backup.

## 5. Create an encrypted backup

After creating the vault and adding your first information:

1. Open **Settings**.
2. Set up Google Drive or OneDrive, or create an encrypted local backup.
3. Check the backup date.
4. Keep the password required to restore it.
5. Make sure that you know where the backup is stored.

The existence of a backup does not by itself guarantee that it can be restored. You must also retain the correct password and access to its storage location.

## 6. Configure the credential provider

![Authentication methods supported by SimplyPassManager]({{ "/assets/manual/en/authentication-methods.webp" | relative_url }})

The credential provider allows Android to display passwords and passkeys stored in SimplyPassManager when a compatible application or website requests sign-in.

To configure it:

1. Open **Settings** in SimplyPassManager.
2. Open **Passkeys**.
3. Tap **Configure credential provider**.
4. Enable SimplyPassManager on the Android screen.
5. Return to the application.

Enabling this provider does not give Android or other applications access to the entire vault. SimplyPassManager offers an applicable credential when a compatible request occurs and you authorize its use.

## 7. Configure the autofill provider

The autofill provider completes traditional username and password forms.

To configure it:

1. Open **Settings**.
2. Open **Autofill**.
3. Tap **Configure autofill**.
4. Select SimplyPassManager as the Android provider.
5. Return to the application.

The credential provider and autofill provider handle different sign-in flows. Configure both for broader compatibility.

## 8. Complete Chrome setup

Chrome may continue using its own password manager even when SimplyPassManager is selected as the Android provider.

If SimplyPassManager detects that this step is missing, it displays:

> **Complete Chrome setup**

Tap **Configure Chrome** and select:

> **Autofill using another service**

When Chrome is already configured this way, SimplyPassManager does not display the notice.

## 9. Configure Microsoft Edge

Microsoft Edge may require additional setup.

From **Settings > Autofill provider**, tap **Configure Edge**. SimplyPassManager displays an explanation before opening the browser.

In Edge, select:

> **Autofill using another service**

Edge may display a dialog that incorrectly refers to Chrome. That dialog belongs to Edge, not SimplyPassManager.

If the option does not remain enabled after restarting:

- keep Edge updated;
- check again that SimplyPassManager remains selected as the Android provider;
- report the problem through **Edge Help and feedback**.

## 10. Create the first entry

On the main screen:

1. Tap the **+** button.
2. Enter a recognizable title.
3. Add the username or email address.
4. Enter a password or use the generator.
5. Add the related website.
6. Select a category if required.
7. Save the entry.

You can later add:

- TOTP codes;
- passkeys;
- a PIN;
- notes;
- custom fields;
- additional domains;
- linked Android applications.

## 11. Test autofill

For an initial test:

1. Open the related website or application.
2. Tap the username or password field.
3. Select the SimplyPassManager suggestion.
4. Unlock the vault if requested.
5. Check the domain or application before continuing.
6. Select the correct entry.

Do not autofill a credential into a destination that you do not recognize.

## 12. Checklist

Before using the vault regularly, check that:

- [ ] I remember or securely retain the master password.
- [ ] I created a recent encrypted backup.
- [ ] I know where the backup is stored.
- [ ] I know the password required to restore it.
- [ ] SimplyPassManager is enabled as the credential provider.
- [ ] SimplyPassManager is enabled as the autofill provider.
- [ ] I reviewed the settings of the browsers I use.
- [ ] I created and tested a first entry.

---

{{ "/en/manual/" | relative_url }}

{{ "/en/manual/vault-and-security/" | relative_url }}
