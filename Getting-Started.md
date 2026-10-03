# Getting Started

**Language:** English · [[Türkçe|Getting Started (TR)]]

After installing (see [[Installation]]), click the claviger icon in the toolbar. If no vault exists yet, the popup shows "Setup isn't finished." with **Start setup**, which opens the setup wizard.

## Setup wizard

| Step | What you do |
| --- | --- |
| 1. Master password | Choose your master password and repeat it. It must be at least 8 characters; a strength hint is shown. Nobody can reset it for you. |
| 2. Recovery code | **Create code** or **Skip for now**. If you create one, save it with **Download as text file** or **Print**, then tick "I saved the code somewhere safe." The code is shown only once. |
| 3. Lock setting | Choose when the vault locks (see below). |
| 4. Storage | **This device only** (default) or **Browser sync**. |
| 5. First account | Add an account now, or **Skip for now and finish**. |

### Recovery code

If you forget your master password, only the recovery code opens your vault. Keep it printed, in a password manager or offline. If you skip it, you can create one later under **Security** (see [[Backups and Recovery]]).

### Lock setting

| Option | Behaviour |
| --- | --- |
| When the browser closes (default) | Enter your password once when the browser opens. |
| When the browser closes or the screen locks | Locks when you lock your computer. Firefox doesn't report screen locks, so there this option locks after 5 minutes of inactivity. |
| After a period of inactivity | 15 min, 1 hour or 4 hours. |
| Never | Anyone with access to this computer can see your codes. Exporting and sensitive settings still require the password. |

You can change it later in [[Settings]].

### Storage

- **This device only:** the vault stays in this browser's local storage. To move devices, take a backup.
- **Browser sync:** the encrypted vault also reaches your other devices signed in to your browser account (up to about 100 KB).

Either way, the vault is encrypted with your master password before it leaves the device, and the password is never sent anywhere. You can switch later under **Backup** → **Storage**.

## Popup basics

- **Unlock:** enter your **Master password** and press Enter. After three wrong passwords, each attempt waits longer.
- **Copy a code:** click the code. The clipboard is cleared 1 minute later by default.
- **Add account:** the + button in the popup (see [[Adding Accounts]]).
- **Manage and settings:** opens the manage page with the **Accounts**, **Preferences**, **Security** and **Backup** sections.
- **Lock:** locks the vault at once.
- **Theme toggle:** switch between light and dark from the popup header.

On a vault with no accounts, the manage page shows the three ways to add your first account: **Scan a QR code on screen**, **Enter manually** and **Import**.

More: [[Using the Popup]]
