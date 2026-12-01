---
title: SimplyPassManager Privacy Policy
lang: en
permalink: /en/privacy-policy/
---

# SimplyPassManager Privacy Policy

**Last updated:** November 29, 2026

[Leer esta política en español](https://mportelj.github.io/simplypassmanager-legal/privacy-policy/)

## 1. Data Controller

SimplyPassManager is an application developed and distributed by:

**Data Controller:** Manuel Portela Jelusich  
**Developer name:** SimplyPassManager  
**Country:** Spain  
**Email:** [simplypassmanager@outlook.com](mailto:simplypassmanager@outlook.com)  
**Website:** [SimplyPassManager legal and privacy information](https://mportelj.github.io/simplypassmanager-legal/)

The data controller may also be referred to as “the developer” in this Policy.

## 2. Scope of this Policy

This Privacy Policy explains how SimplyPassManager accesses, uses, stores, and protects information when a person installs or uses the application.

SimplyPassManager is a credential manager for Android. Its main purpose is to allow users to store and organize access information in an encrypted vault that remains under their control.

Depending on the device, Android version, and enabled features, SimplyPassManager may manage:

- usernames;
- passwords and PINs;
- web addresses and domains;
- associations with Android applications;
- notes and other fields added by the user;
- categories and favorites;
- TOTP secrets and configurations;
- passkeys and their associated metadata;
- security settings;
- encrypted vault backups;
- information required to import, export, restore, or synchronize the vault.

This Policy applies to the SimplyPassManager application and to information processed directly by the developer.

External services that users choose to connect are also subject to their own terms and privacy policies.

## 3. General Principles

SimplyPassManager is designed according to the following principles:

- local storage of the vault;
- encryption of sensitive information;
- minimization of data access;
- optional use of external services;
- user control over connected features;
- no advertising;
- no sale of personal data;
- no proprietary SimplyPassManager user accounts;
- transparency regarding connections to external services.

The developer does not operate a proprietary server that receives or stores the contents of the vault.

The developer cannot access passwords, TOTP secrets, passkeys, notes, or other information stored in a user's vault.

## 4. Information Stored Locally

The vault and the preferences required for SimplyPassManager to operate are stored on the device.

Stored information may include:

- credentials entered by the user;
- usernames;
- passwords and PINs;
- web addresses;
- application identifiers;
- notes;
- categories;
- favorites;
- TOTP secrets;
- passkeys and related metadata;
- security preferences;
- synchronization status and settings;
- backup information;
- autofill settings;
- credential provider settings;
- language and operating preferences.

This information is used exclusively to provide the features requested by the user.

Local information remains on the device unless the user expressly decides to:

- export it;
- copy it to the clipboard;
- share it;
- use it to complete a form;
- check a password through an external service;
- create a backup;
- synchronize an encrypted backup;
- use a passkey or credential with a compatible service.

## 5. Master Password and Encryption

The master password is used to protect access to the vault and to derive the cryptographic elements required to encrypt or decrypt its contents.

SimplyPassManager does not store the master password in readable form and does not provide a recovery system that would allow the developer to learn it, display it to the user, or reconstruct it if it is lost or forgotten.

The application uses cryptographic mechanisms to protect the vault, backups, and certain authentication information. These mechanisms include, among others:

- key derivation using PBKDF2;
- authenticated encryption using AES-GCM;
- protected key storage using Android mechanisms;
- random parameters required for encryption;
- integrity verification of encrypted information.

Losing the master password may permanently prevent access to the vault and to encrypted backups protected with it.

The user is responsible for:

- keeping the master password safe;
- choosing a sufficiently strong password;
- not sharing it;
- maintaining up-to-date encrypted backups;
- periodically verifying that backups can be located and restored;
- retaining alternative recovery methods provided by external services.

## 6. Biometric Authentication

When biometric unlocking is enabled, SimplyPassManager uses the authentication mechanisms provided by Android and the device hardware.

SimplyPassManager does not receive or store:

- fingerprint images;
- facial images;
- biometric templates;
- original biometric data.

Android informs the application of the outcome of the authentication process.

Cryptographic material used to facilitate unlocking is protected through the operating system's security and key-storage mechanisms.

The availability and security of this feature depend on the device, Android, and the configured screen-lock method.

## 7. Autofill

SimplyPassManager may operate as an Android autofill service.

To provide relevant credentials, the application may receive and analyze contextual information supplied by Android, such as:

- field identifiers and types;
- the website domain or address;
- the package identifier of the requesting application;
- the form structure;
- indications relating to username, password, or other compatible fields.

This information is used to identify compatible entries and display autofill suggestions.

SimplyPassManager does not use autofill context information for:

- advertising;
- commercial profiling;
- cross-application tracking;
- sale of information;
- purposes unrelated to providing the requested service.

Users should verify the domain, application, and selected entry before approving an autofill request.

A match between an entry and an application or website does not guarantee the legitimacy or security of the destination service.

## 8. Passkeys and Credential Provider

SimplyPassManager may act as an Android credential provider to create, store, retrieve, and use passkeys with compatible services.

During these operations, the application may process:

- the identifier of the requesting service;
- the domain or relying-party identifier;
- the user identifier supplied by the service;
- the credential identifier;
- the public key;
- protected private cryptographic material;
- associated names or labels;
- metadata required to locate and use the passkey.

The private key associated with a passkey remains protected within the vault and is not sent to the developer.

When a passkey is used, the destination service receives the cryptographic response required to verify authentication. The external service stores the public key and account information in accordance with its own policy.

Deleting a passkey from SimplyPassManager does not necessarily mean that the external service will automatically delete the associated record.

Complete revocation may also require deleting the passkey from the security settings of the relevant service.

## 9. TOTP Codes

SimplyPassManager may store TOTP secrets and generate temporary verification codes.

TOTP settings may be entered:

- manually;
- through a compatible code;
- by scanning a QR code compatible with the `otpauth` format.

The TOTP secret is stored inside the encrypted vault.

The code is generated on the device using the stored secret, the relevant settings, and the system time.

The developer does not receive:

- the TOTP secret;
- generated temporary codes;
- recovery codes;
- information about the accounts on which they are used.

Users should retain the recovery codes provided by each service.

Losing the vault, master password, or TOTP secret may prevent access to the protected account.

## 10. Camera and QR Code Scanning

SimplyPassManager may request access to the camera when the user starts a feature that requires scanning a QR code, for example to import a compatible TOTP configuration.

Images captured to recognize the code are processed for the purpose of interpreting its contents.

SimplyPassManager does not use these images for:

- advertising;
- identity recognition;
- tracking;
- profiling;
- sale of information.

The application does not retain a photograph of the QR code after it has been interpreted.

Camera permission may be denied or revoked in Android settings. If permission is denied, scanning features will not be available, but users may continue to use features that do not depend on the camera.

QR codes related to passkeys do not necessarily contain a TOTP configuration and must be handled through the relevant credential flow.

## 11. Clipboard

When a user copies a username, password, TOTP code, or other information, SimplyPassManager temporarily places that content on the Android clipboard.

The application may attempt to clear copied content after the period configured or defined by the featurevior depends on:

- Android;
- the device manufacturer;
- device settings;
- installed applications;
- cross-device clipboard synchronization features;
- operating-system permissions and restrictions.

Other applications or system components may access clipboard content before it is deleted, subject to their permissions and the behavior of the operating system.

Users should use copy features with care and avoid copying sensitive information when it is not necessary.

## 12. Backups, Import, and Export

SimplyPassManager allows operations such as:

- creating encrypted backups;
- exporting the vault;
- restoring a backup;
- importing compatible data;
- importing compatible KeePass databases;
- saving files through the Android document picker;
- exporting data in formats identified by the application.

When exporting or saving a file, the user chooses its location and is responsible for protecting it.

Some exports may provide less protection than the encrypted vault.

When an export may contain readable or less-protected information, SimplyPassManager may display a warning before continuing.

The developer does not receive imported or exported files.

Files may become accessible to:

- the selected storage provider;
- the application chosen to share them;
- other applications with access to the location;
- anyone with access to the device or selected destination.

The existence of a local or remote backup does not by itself guarantee that it can be restored. Users must retain the required password, check synchronization status, and periodically verify the restoration procedure.

## 13. Optional Synchronization with Google Drive

Connecting to Google Drive is optional and begins only when the user configures it.

SimplyPassManager uses Google authorization to access the storage space required to manage the backup or synchronization requested by the user.

The application may process:

- technical authentication information;
- authorization tokens;
- technical file identifiers;
- metadata required to locate and update the backup;
- the encrypted vault file;
- synchronization status, date, and result.

The developer does not receive the password for the user's Google Account.

SimplyPassManager uses the granted access to:

- create the relevant backup;
- locate it;
- download it;
- update it;
- restore it;
- delete it when permitted by the feature and authorization.

SimplyPassManager does not use Google Drive data for:

- advertising;
- profiling;
- marketing;
- sale of information;
- cross-application tracking.

Files stored in Google Drive are subject to Google's processing practices and terms.

Users may disconnect Google Drive from SimplyPassManager and may manage or revoke authorization through their Google Account.

Further information:

- [Google Privacy Policy](https://policies.google.com/privacy?hl=en)
- [How Google Drive protects privacy and keeps users in control](https://support.google.com/drive/answer/10375054?hl=en)

## 14. Optional Synchronization with Microsoft OneDrive

Connecting to Microsoft OneDrive is optional and begins only when the user configures it.

SimplyPassManager uses Microsoft authentication and authorization mechanisms to access the required storage through Microsoft Graph.

The application may process:

- technical authentication information;
- basic account identifiers required for the session;
- authorization tokens;
- technical file identifiers and metadata;
- the encrypted vault file;
- synchronization status, date, and result.

The developer does not receive the password for the user's Microsoft account.

Tokens required to maintain the session or request access to the file are managed through the Microsoft authentication libraries and mechanisms used by the application.

SimplyPassManager uses the granted access to:

- create the relevant backup;
- locate it;
- download it;
- update it;
- restore it;
- delete it when permitted by the feature and authorization.

SimplyPassManager does not use OneDrive data for:

- advertising;
- profiling;
- marketing;
- sale of information;
- cross-application tracking.

Files stored in OneDrive are subject to Microsoft's terms and policies.

Users may disconnect OneDrive from SimplyPassManager and may manage or revoke authorization through their Microsoft account.

Further information:

- [Microsoft Privacy Statement](https://www.microsoft.com/en-us/privacy/privacystatement)
- [Privacy, security, and compliance in OneDrive](https://learn.microsoft.com/en-us/sharepoint/onedrive-privacy-security-overview)

## 15. Compromised Password Checks

SimplyPassManager may allow users to check whether a password appears in known collections of exposed passwords.

This feature uses the Pwned Passwords service provided by Have I Been Pwned.

The application does not send the complete password to the service.

The process consists of:

1. calculating a SHA-1 cryptographic digest of the password on the device;
2. sending only the first five characters of that digest;
3. receiving a set of possible matches;
4. comparing the remainder of the digest locally;
5. displaying the result to the user.

SHA-1 is not used in this process to encrypt or store the password. It is used to implement the service's range-query protocol.

The external service may receive technical information inherent in an Internet connection, such as:

- the IP address;
- network headers;
- the date and time of the request;
- an application-identifying user agent.

That processing is carried out by the service provider.

Further information:

- [Have I Been Pwned Privacy Policy](https://haveibeenpwned.com/Privacy)

## 16. Notifications

SimplyPassManager may request permission to display notifications relating to application features, for example:

- synchronization status or failures;
- operations requiring attention;
- notices relating to credential changes;
- relevant operational information.

Users may deny or revoke this permission in Android settings.

SimplyPassManager does not use notifications for behavioral advertising.

## 17. Email Communications

When a person contacts the developer at:

[simplypassmanager@outlook.com](mailto:simplypassmanager@outlook.com)

the following data may be processed:

- the email address;
- the name or alias used;
- the subject;
- the message content;
- attached files or screenshots;
- technical information voluntarily provided.

The purposes are to:

- respond to the enquiry;
- investigate an issue;
- handle a privacy request;
- maintain communication relating to SimplyPassManager;
- keep a record of the action taken where necessary.

Messages will be retained for as long as necessary to handle the enquiry and, where applicable, document its resolution or comply with legal obligations.

Users should not send by email:

- passwords;
- TOTP secrets;
- private keys;
- recovery codes;
- unprotected vault files;
- authentication tokens;
- screenshots displaying real credentials.

## 18. Advertising, Analytics, and Tracking

SimplyPassManager does not display advertising.

The current version of the application does not include Firebase Analytics, Google Analytics, or Firebase Crashlytics, and does not use the Android Advertising ID.

SimplyPassManager does not use vault data for:

- advertising;
- direct marketing;
- sale of information;
- commercial profiling;
- cross-application tracking;
- automated decisions producing legal or similarly significant effects.

External providers selected by the user may process technical information in accordance with their own policies.

## 19. User Accounts

SimplyPassManager does not create or administer its own user account.

Google or Microsoft accounts connected to synchronize the vault are external accounts administered by those providers.

Removing SimplyPassManager, deleting the vault, or disconnecting synchronization does not automatically delete the Google or Microsoft account.

An external account must be deleted or revoked through the relevant provider's tools.

## 20. Reasons for Processing

Local information is processed to provide the features requested by the user when installing and using SimplyPassManager.

Optional operations, such as:

- enabling biometrics;
- using the camera;
- connecting Google Drive;
- connecting OneDrive;
- checking compromised passwords;
- exporting or sharing files;
- copying information to the clipboard;

are initiated by the user's decision and may be disabled, avoided, or revoked through the application, Android, or the relevant provider.

When a user contacts the developer by email, the information provided is processed to respond to the request and maintain necessary communication.

## 21. Disclosure and Sharing of Data

The developer does not sell or rent personal data.

The contents of the vault are not shared with the developer.

Third parties may be involved when the user activates a feature that requires them:

- Google, for authentication and Google Drive;
- Microsoft, for authentication, Microsoft Graph, and OneDrive;
- Have I Been Pwned, for the optional check using hash prefixes;
- Android and the device manufacturer, for system features;
- the destination application or website when the user uses autofill, passkeys, or opens a link;
- the application or provider selected to export, share, or save a file;
- the email provider when the user contacts support;
- Google Play, for distribution, updates, and store features.

Each third party acts in accordance with its own terms, policies, and responsibilities.

## 22. International Processing

Google, Microsoft, Have I Been Pwned, GitHub, and other providers may process technical information or files in countries other than the user's country of residence.

The location, applicable safeguards, and transfer mechanisms depend on the provider, account type, and service configuration.

Users should consult the relevant provider's policy for details of its international processing.

## 23. Retention of Information

### Local Information

The vault and preferences remain on the device while retained by the application and until the user:

- deletes entries;
- resets or deletes the vault;
- clears the application's data;
- uninstalls the application;
- uses an available deletion feature.

### External Backups

Backups on Google Drive or OneDrive remain in the external account until they are deleted through SimplyPassManager, by the user, or by the relevant provider.

Uninstalling SimplyPassManager does not necessarily delete remote backups.

### Exported Files

Exported files remain in the selected location until the user or storage provider deletes them.

### Support Data

Messages sent to the support email address will be retained for as long as necessary to respond, investigate the issue, and address possible legal obligations.

## 24. Deletion and Control of Data

Users retain control over the vault and may, depending on the available features:

- delete entries;
- delete stored passkeys;
- modify or delete TOTP configurations;
- delete or reset the vault;
- export a backup;
- delete exported files;
- disconnect Google Drive;
- disconnect OneDrive;
- revoke access through Google or Microsoft;
- delete remote backups;
- clear the application's data through Android;
- uninstall SimplyPassManager.

Uninstalling may delete local information, but does not automatically delete:

- remote backups;
- exported files;
- data sent to other applications;
- records retained by external services;
- Google or Microsoft accounts;
- passkeys registered with the destination service.

Users must review and delete these items with each provider where necessary.

## 25. Security

SimplyPassManager applies technical measures intended to protect information, including:

- vault encryption;
- key derivation;
- authenticated encryption;
- locking with a master password;
- optional integration with biometric authentication;
- access control through Android;
- encrypted backups;
- scheduled clipboard clearing;
- encrypted connections to external services.

No system can guarantee absolute security.

Protection also depends on:

- the strength of the master password;
- device security;
- Android updates;
- the device screen-lock method;
- installed applications;
- external accounts;
- available backups;
- user actions.

Users should retain independent recovery methods for important accounts.

## 26. Children

SimplyPassManager is not specifically designed for children.

The application is not intended to collect children's data or provide targeted advertising.

Where applicable law requires permission from a parent or legal guardian, use by a minor must take place with that permission and supervision.

## 27. Data Protection Rights

Where the developer processes personal data that identifies a person, that person may, where applicable, exercise the rights recognized by applicable law, including:

- access;
- rectification;
- erasure;
- objection;
- restriction of processing;
- data portability;
- the right not to be subject to decisions based solely on automated processing that produce legal or similarly significant effects.

Requests may be sent to:

[simplypassmanager@outlook.com](mailto:simplypassmanager@outlook.com)

The request should clearly state:

- the right the person wishes to exercise;
- the information or communication concerned;
- the information reasonably required to verify the identity of the requester.

Because the developer cannot access the vault and does not administer proprietary SimplyPassManager accounts, the developer may not hold data that would allow a request relating to local content or an external account to be fulfilled from the developer's systems.

Users may also lodge a complaint with the relevant supervisory authority.

In Spain, further information is available from the:

[Spanish Data Protection Agency](https://www.aepd.es/)

## 28. Changes to this Policy

This Privacy Policy may be updated to reflect:

- changes to SimplyPassManager;
- new features;
- changes to external services;
- legal or regulatory changes;
- security improvements;
- clarifications regarding data processing.

The date of the latest update will be displayed at the beginning of the document.

When a change significantly affects the processing of information, it may be communicated through:

- the application;
- the website;
- the Google Play listing;
- email, where appropriate;
- any other suitable means.

## 29. Contact

For questions about this Privacy Policy, SimplyPassManager, or the processing of information:

**Data Controller:** Manuel Portela Jelusich  
**Email:** [simplypassmanager@outlook.com](mailto:simplypassmanager@outlook.com)  
**Website:** [SimplyPassManager legal and privacy information](https://mportelj.github.io/simplypassmanager-legal/en)
