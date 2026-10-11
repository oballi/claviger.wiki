# claviger

**Open Source 2FA Authenticator for Chrome and Firefox.** claviger keeps your TOTP, HOTP and Steam Guard codes in an encrypted vault on your own device and shows the right code when a site asks for it.

**Language:** English · [[Türkçe|Home (TR)]]

> **Install:** [Chrome Web Store](https://chromewebstore.google.com/detail/claviger/lnpdgnhoakebbhkdhchedgpfnmcpadbg) · [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/claviger/)

## Key features

| Area | What you get |
| --- | --- |
| Codes | TOTP, HOTP and Steam Guard codes with a countdown for each one |
| This site | Accounts you linked to a site appear at the top when you are on that site; nothing is guessed from names |
| Fill on request | Alt+Shift+O or right-click a code field and choose "Fill with claviger"; only linked https sites |
| Adding accounts | Scan a QR code on the screen, use an image file, paste an image (Ctrl+V) or type the setup key |
| Organizing | Groups, pinned accounts, search, drag-and-drop sort mode |
| Security | AES-256-GCM per account, master password (Argon2id), optional recovery code, configurable auto-lock |
| Safety nets | Recently deleted (30 days), daily encrypted local copies (last 7 kept), backup reminder |
| Moving in and out | Imports from Google Authenticator, Aegis, 2FAS, Bitwarden and other apps (see [[Import and Export]]); exports to `.claviger`, Aegis or `otpauth://`; move accounts to a phone via QR |
| Privacy | No account, no server, no analytics; the only network request is the optional clock check |

## Pages

- [[Installation]]: store links, moving from a manual install, manual install from a GitHub release
- [[Getting Started]]: the setup wizard and popup basics
- [[Adding Accounts]]: QR scan, images, manual entry, Steam, HOTP
- [[Using the Popup]]: copy, This site, search, keyboard, view modes, autofill
- [[Import and Export]]: supported sources and formats, duplicates, moving to a phone
- [[Backups and Recovery]]: backups, automatic copies, recently deleted, recovery code
- [[Security]]: security model, known limitations, permissions, reporting
- [[Settings]]: Preferences and Security tabs
- [[FAQ and Troubleshooting]]
- [[Contributing]]

## Links

- Repository: https://github.com/oballi/claviger
- Releases: https://github.com/oballi/claviger/releases
- Security policy: [SECURITY.md](https://github.com/oballi/claviger/blob/main/SECURITY.md)
- Changelog: [CHANGELOG.md](https://github.com/oballi/claviger/blob/main/CHANGELOG.md)
