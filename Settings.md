# Settings

**Language:** English · [[Türkçe|Settings (TR)]]

Open the popup and click **Manage and settings** (gear icon). The manage page has four sections: **Accounts**, **Preferences**, **Security** and **Backup** (see [[Backups and Recovery]] and [[Import and Export]] for Backup).

## Preferences

How claviger looks and opens. These settings don't ask for your password.

### Appearance

| Setting | Options | Default |
| --- | --- | --- |
| Theme | System, Light, Dark | System |
| Language | System, English, Türkçe | System |
| Code view | Normal, Compact, Hidden | Normal |

- **Theme** applies to the popup and the manage page. The popup and manage headers also have a one-click light/dark toggle.
- **Language:** System follows the browser languages and falls back to English. The browser menu entry and the shortcut descriptions follow the browser language and are not changed here.
- **Hidden:** codes stay hidden; the eye icon shows one for 10 s, clicking copies.

### Opening

| Setting | Options | Default |
| --- | --- | --- |
| Open as | Popup, Window, Side panel | Popup |
| Popup size | Small, Medium, Large | Medium |

A window or side panel stays open when you copy a code. Popup size applies to the popup only, from the next time it opens.

### Shortcuts and codes

- **Keyboard in the popup:** `/` search, type a letter → search, ↑↓ move, Enter copy, Shift+Enter fill, Esc clear/close.
- **Keyboard shortcut: Alt+Shift+O** fills the current site's code. Change it at `chrome://extensions/shortcuts` in Chrome, or in Firefox via Add-ons → gear → **Manage Extension Shortcuts**.
- **Lock shortcut:** not assigned by default; assign one in the same place.
- **Clock check:** if codes are rejected, **Check now** compares your computer's clock once with Google's server. The browser asks for permission for `www.google.com`; the request runs only when you ask. If the clock is off, codes are corrected accordingly (**Remove correction** undoes it). If the clock is right, the check is turned off.

## Security

Changes that protect the vault ask for your master password.

### Access

| Setting | What it does |
| --- | --- |
| Master password → **Change password** | Changing it leaves accounts untouched; only the vault key is re-protected. Minimum 8 characters. |
| Recovery code → **Create code** / **Create new code** | Creating a new code makes the old one stop working. |

### Lock

When the vault locks on its own:

- When the browser closes (default)
- When the browser closes or the screen locks (in Firefox: after 5 minutes of inactivity)
- After a period of inactivity: 15 min, 1 hour, 4 hours
- Never (anyone with access to this computer can see your codes)

### Clipboard and secret keys

| Setting | Options | Default |
| --- | --- | --- |
| Clear clipboard | After 30 s, After 1 min, Never | After 1 min |
| Ask for the password to show a secret key | On / off | On |

- Anything else you copy before the clipboard is cleared is wiped too.
- With "Ask for the password to show a secret key" on, viewing an account's setup key and QR code asks for the password every time. If you turn it off, anyone at this computer can copy every secret key while the vault is open.

### Danger zone

**Delete vault** permanently removes all accounts from this device (from all synced devices if the vault is in browser sync). Type **DELETE** to confirm. Take a backup first.

## Backup section settings

- **Storage:** **Move to browser sync** / **Keep on this device only**. Shows how much storage is used.
- **Backup reminder:** Off, 14, 30 (default) or 90 days.
