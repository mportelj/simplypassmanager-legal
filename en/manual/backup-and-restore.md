---
title: Backup and Restore
lang: en
translation_key: manual-backup-restore
permalink: /en/manual/backup-and-restore/
---

{% include language-switcher.html %}

# Backup and Restore

Encrypted backups allow the vault to be recovered after changing devices, clearing data, or reinstalling the application.

## Backup types

- **Encrypted local backup:** an `.spm` file stored in a selected location.
- **Google Drive:** an encrypted copy associated with the authorized account.
- **OneDrive:** an encrypted copy associated with the authorized account.

## Before relying on a backup

Check the date, location, restore password, and access to the external account. Having a file does not guarantee that it can be restored.

## Restore

1. Select the correct source.
2. Locate the expected backup.
3. Enter the password used to create it.
4. Review the summary before confirming.
5. Check entries after restoration.

Restoration may replace the current local contents. Create a recent backup first if it must be retained.

## Change devices

Verify the backup on the old device, retain recovery credentials, and restore on the new device before erasing the old one.

## Synchronization

Synchronization depends on connectivity, authorization, storage space, and provider availability. Review warnings and the latest synchronization date.

---

{{ "/en/manual/totp/" | relative_url }}

{{ "/en/manual/" | relative_url }}

{{ "/en/manual/troubleshooting/" | relative_url }}
