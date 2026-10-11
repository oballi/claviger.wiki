# FAQ and Troubleshooting

**Language:** English · [[Türkçe|FAQ and Troubleshooting (TR)]]

### I forgot my master password.

If you created a recovery code: on the popup lock screen click **I forgot my password**, enter the **Recovery code** and a **New master password**. You get a new recovery code; the old one stops working. See [[Backups and Recovery]].

Without a recovery code, the vault can't be opened. Nobody can reset the password. If you have an exported backup, you can set up a new vault and import it with the backup's password.

### My accounts are gone after I moved the Chrome extension folder.

This only affects manual installs. With **Load unpacked**, the extension's data is tied to the folder. Load the extension again from the **original folder path**. If the old folder is gone, set up again and import your exported backup. See [[Installation]].

### Firefox: the add-on is gone after a restart.

You installed the release zip by hand, which Firefox only accepts as a temporary add-on and removes when it closes. Install claviger from [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/claviger/) instead (see "Moving from a manual install" on [[Installation]]). To keep using the zip, load it again from `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on**, and keep an exported backup so you can import your accounts if they are not there.

### The site doesn't accept my codes.

1. **Check the clock.** TOTP codes depend on the time. Go to **Preferences** → **Clock check** → **Check now**. If your computer's clock is off, claviger corrects codes accordingly and the popup shows "Correcting clock difference". You can undo it with **Remove correction**.
2. **Check the account settings.** If the site used non-default settings, the type, algorithm, digits or period must match (**Advanced** when adding). Scanning the QR code or pasting the `otpauth://` link fills them correctly.
3. **Use the right copy.** If you have duplicates, an old copy may be left from a reset. See "Finding duplicates" on [[Import and Export]].
4. **HOTP:** if the counter got out of step, generate a new code with the account's new-code button.

### Autofill doesn't fill anything.

- It works only on **https** pages and only for accounts **linked** to that site. Link the account from the popup row menu → **Link to this site**.
- The shortcut and the context menu fill only when exactly one linked account matches. If the toolbar icon shows **?**, none or several matched; use the popup and press **Shift+Enter** on the account you want.
- If the vault is locked, the shortcut opens the popup first.

### Should I use "This device only" or "Browser sync"?

| | This device only | Browser sync |
| --- | --- | --- |
| Where the vault is | This browser's local storage | Your browser account's sync storage, on all signed-in devices |
| Size limit | – | Up to about 100 KB |
| Encryption | Encrypted | Encrypted before it leaves the device; the password is never sent |
| Moving devices | Take a backup | Automatic |

Either way: lock settings, **Recently deleted** and automatic copies stay on each device and are not synced. Deleting the vault while it is in sync removes it from all synced devices. Switch under **Backup** → **Storage**. If sync storage is almost full, the popup tells you.

### Is browser sync the same as a backup?

No. Sync mirrors the vault, including deletions. Export a `.claviger` backup and keep it somewhere safe.

### "Too many wrong attempts. Try again in n s."

After three wrong passwords each attempt waits longer, up to 60 seconds. Nothing is deleted.

### "Update required."

The vault was created by a newer claviger version. Update the extension; older versions never modify data written by a newer one.

### "Vault unreadable." / "Some accounts couldn't be read."

Nothing has been deleted. See "Damaged vault" on [[Backups and Recovery]], and the **Maintenance needed.** notice on the **Accounts** page.

### Where are the store versions?

[Chrome Web Store](https://chromewebstore.google.com/detail/claviger/lnpdgnhoakebbhkdhchedgpfnmcpadbg) and [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/claviger/). A new release can reach the stores a few days after [GitHub Releases](https://github.com/oballi/claviger/releases), while the stores review it.
