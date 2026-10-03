# Import and Export

**Language:** English · [[Türkçe|Import and Export (TR)]]

Both live on the manage page under **Backup**. Exporting asks for your master password again.

## Importing

Go to **Backup** → **Import** and do one of these:

- drop a backup file, or click **Choose file** (up to 20 files at a time, 5 MB max per file),
- paste a QR image with **Ctrl+V**,
- open **Paste text** and paste backup text or `otpauth://` links, then **Preview**.

If the file is password protected, claviger asks for the **File password**. You then see exactly what will be added before anything is saved: each account is marked **New**, **Already added** or with the reason it can't be imported. Select the accounts and click **Add accounts (n)**. Accounts you already have are not duplicated. An automatic copy of the vault is taken before the import.

### Supported sources

| Source | Plain | Encrypted | Notes |
| --- | --- | --- | --- |
| Google Authenticator | ✓ | – | Export QR codes (as image, screenshot or scanned from the screen) or `otpauth-migration://` links |
| Authenticator extension | ✓ | ✓ | Backup file of the Authenticator browser extension |
| Aegis | ✓ | ✓ | |
| 2FAS | ✓ | ✓ | |
| Proton Authenticator | ✓ | ✓ | |
| Bitwarden | ✓ | – | Unencrypted `.json` export only |
| andOTP | ✓ | ✓ | Encrypted backups need andOTP 0.6.3 or newer. Choose binary (encrypted) backups one at a time. |
| FreeOTP+ | ✓ | – | |
| Stratum (Authenticator Pro) | ✓ | ✓ | |
| Raivo | ✓ | – | |
| claviger | – | ✓ | `.claviger` backup |
| `otpauth://` links | ✓ | – | One link per line |

**From Google Authenticator on your phone:** tap Export in the app, then paste a screenshot of the QR code it shows into **Import** (or scan it from the screen with **Scan a QR code on screen**).

If a file isn't recognised, claviger says so and adds nothing.

## Exporting

Go to **Backup** → **Export** and choose a format:

| Format | Encrypted | Use it for |
| --- | --- | --- |
| **Encrypted claviger backup** (recommended) | Yes | Your own backups and moving to another device. Use the vault password or a different backup password. |
| **Aegis (encrypted)** | Yes | Opening in Aegis. Needs a password chosen for this export, different from your vault password. |
| **Plain otpauth list** | No | Importing into another app right away |
| **Aegis (plain JSON)** | No | Readable by Aegis and others |

Plain exports are unencrypted: anyone who finds the file can generate your codes. You must tick "I understand the secret keys will be exposed" before downloading.

A `.claviger` backup keeps your groups. Unreadable entries are left out of a backup and reported.

## Finding duplicates

When claviger finds duplicates, the **Accounts** page shows "n duplicate accounts found" with **Review**:

- **Identical accounts** (same key and settings): pick one to **Keep** and click **Merge**. The others move to **Recently deleted**, and you can undo the merge.
- **Same key, different settings:** they produce different codes, so they are not merged.
- **Similar names, different keys:** often an old copy after a reset. Check which one still works, then delete the other.

## Moving accounts to a phone

These show QR codes on screen. They hide themselves after a short time. Anyone who scans them can generate your codes, so scan them only with your own phone, and check one code on the phone before deleting anything in claviger.

- **One account:** on the manage page, edit the account and choose **Show as QR to move to a phone**.
- **Several accounts:** **Backup** → **Move to a phone (Google Authenticator format)** → **Choose accounts…** → **Show QR codes**. Google Authenticator and compatible apps can scan them. This is not a backup.

Google Authenticator format limits: only TOTP and HOTP; 6 or 8 digits (7-digit codes are not supported); TOTP only with a 30-second period. Steam codes can only be moved to apps with Steam support (for example Aegis).
