# Backups and Recovery

**Language:** English · [[Türkçe|Backups and Recovery (TR)]]

claviger has several safety nets. Only an **exported backup** protects you if you lose the device or the browser profile.

| Safety net | Where it lives | Protects against |
| --- | --- | --- |
| Encrypted backup (`.claviger`) | A file you keep | Losing the device, browser or extension data |
| Automatic copies | This device | Mistakes, a bad import, a damaged vault |
| Recently deleted | This device, 30 days | Deleting the wrong account |
| Recovery code | Wherever you saved it | Forgetting the master password |

## Encrypted backup

Manage page → **Backup** → **Export** → **Encrypted claviger backup** → **Download backup**. Choose **Use the vault password** or **Use a different password**, then confirm with your master password.

To restore, import the file under **Backup** → **Import** (see [[Import and Export]]). Accounts you already have are not duplicated.

## Backup reminder

A small reminder appears when you have not exported a backup for a while: **Back up** or **Not now** (hides it for 7 days). Set the interval under **Backup** → **Backup reminder**: Off, 14, 30 (default) or 90 days. Automatic copies do not count as backups, because they live on the same device.

## Automatic copies

An encrypted copy of the vault is kept on this device every day and before risky changes (import, delete, move, restore, repair, recovery, merging duplicates). The last 7 are kept. Copies of an empty vault are not kept.

**Backup** → **Automatic copies** lists them. **Restore** adds only missing accounts; nothing is deleted. A copy that belongs to another vault asks for that vault's master password. If your vault is empty and a copy exists, claviger offers "Restore from an automatic copy".

## Recently deleted

Deleted accounts are kept encrypted for 30 days, then removed from the list. They are not synced to other devices, and codes are never shown there.

- **Popup:** the **Recently deleted · n** link at the bottom → **Restore**.
- **Manage page:** **Accounts** → **Recently deleted**: **Restore**, **Remove from list** or **Remove all from list…**.
- Right after a delete, the popup offers **Undo**.

## Recovery code

The recovery code is the only way into your vault if you forget your password.

- **Create or replace:** **Security** → **Recovery code** → **Create code** / **Create new code**. A new code makes the old one stop working.
- If you haven't confirmed saving your code, **Security** reminds you; click **I saved it** or create a new one.

## Forgot your password

1. On the popup lock screen, click **I forgot my password**. The manage page opens.
2. Enter your **Recovery code** and a **New master password**, then **Unlock vault**.
3. claviger shows a new recovery code; your old one no longer works. Save the new one.

Without a recovery code, a forgotten password cannot be recovered: nobody, including the developers, can reset it. Restoring an exported backup still needs that backup's password.

## Damaged vault

If the vault can't be read, nothing is deleted. The manage page lets you move the damaged data aside (type **MOVE ASIDE** to confirm) and set up a new vault, then restore a backup or an automatic copy from **Backup**. Removing the extension would delete this data; if you have no backup, keep it installed and report the problem.
