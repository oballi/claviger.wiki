# Adding Accounts

**Language:** English · [[Türkçe|Adding Accounts (TR)]]

Open the popup and click **Add account** (the + button). You get three options: **Scan a QR code on screen**, **Enter manually** and **Import**.

## Scan a QR code on screen

1. Open the tab that shows the site's 2FA setup QR code.
2. Click the claviger icon → **Add account** → **Scan a QR code on screen**.
3. claviger captures the visible tab and opens a scan page. The QR code is found automatically.
4. Click **Add** next to the account. If a QR code holds several accounts (for example a Google Authenticator export), choose **Preview and import**.

If nothing is found, choose **Scan by selecting an area** and draw a box around the QR code, then **Scan selected area**. With the keyboard, focus the image, move the box with the arrow keys and resize it with Shift.

The scan page has **Link to this site (domain)**, ticked by default, so the account shows under **This site** on the site you scanned.

Some pages can't be scanned. In that case, take a screenshot of the QR code and import it as an image (below).

## QR image: paste or upload

- **Paste:** on the **Add account** screen, paste a QR image with **Ctrl+V**.
- **Upload:** on the manage page, go to **Backup** → **Import**, drop an image file or use **Choose file**. You can also paste a QR image there with Ctrl+V.
- Supported image types in the file picker: PNG, JPEG, WebP, GIF. Up to 20 files at a time.
- QR images are decoded locally on your device.

## Enter manually

Choose **Enter manually**:

| Field | Notes |
| --- | --- |
| Setup key or otpauth:// link | The setup key (Base32: only A–Z and 2–7), or a full `otpauth://` link |
| Service | For example the site name |
| Account | For example your user name or e-mail |
| Link to this site (domain) | Ticked by default when the popup was opened on a site |

**Pasting an `otpauth://` link** into the setup-key field fills the whole form (service, account, type and the advanced values).

**Advanced** shows extra settings. Leave them at their defaults unless the site says otherwise:

| Setting | Options | Default |
| --- | --- | --- |
| Type | TOTP, HOTP, Steam | TOTP |
| Algorithm | SHA1, SHA256, SHA512 | SHA1 |
| Digits | 6, 7, 8 | 6 |
| Period (s) | 1–300 (TOTP only) | 30 |

If another account already has the same name, claviger warns you and offers **Save anyway**. An identical account (same key and settings) is not added twice.

## Steam Guard

Steam Guard codes use the **Steam** type: choose **Advanced** → **Type** → **Steam** and enter the account's setup key. An `otpauth://` link with `encoder=steam` is also recognised as Steam. Steam accounts can also come in through imports (see [[Import and Export]]).

## HOTP (counter-based)

Choose **Advanced** → **Type** → **HOTP**. An HOTP account shows a "new code" button in the popup that advances the counter and generates the next code. When you paste an `otpauth://hotp/...` link, its counter is used.

## Linking a site

An account linked to a site appears under **This site** when you open the popup on that site, and only linked accounts can be filled into a page. Ways to link:

- Keep **Link to this site** ticked while adding.
- In the popup, open the account's row menu and choose **Link to this site**.
- On the manage page, edit the account and add sites under **Sites** (press Enter or type a comma to add one). In the popup, **Edit…** shows the **Linked sites** and lets you unlink them.

See [[Using the Popup]].
