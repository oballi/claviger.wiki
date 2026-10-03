# Using the Popup

**Language:** English · [[Türkçe|Using the Popup (TR)]]

## Copying codes

- Click a code to copy it. The row shows **Copied**.
- The clipboard is cleared 1 minute after copying by default (30 s or never are also available; see [[Settings]]). Anything else you copy in the meantime is cleared too.
- **Next code:** in the last 7 seconds of a period, the next code appears dimmed next to the current one; copying then gives the next code. When time runs out, the row shows a seconds counter.
- **HOTP** accounts have a button that generates a new code.

## The popup sections

| Section | What is in it |
| --- | --- |
| This site | Accounts linked to the site in the current tab, with the site name. Nothing is guessed from account names. |
| Pinned | Accounts you pinned (when you have no groups) |
| All accounts | Everything else (when you have no groups) |
| Your groups | When you use groups, one collapsible section per group plus **Ungrouped** |

When you search, the list shows **Results**. At the bottom, **Recently deleted · n** opens the deleted accounts.

## Row menu

Each account has a menu with:

- **Link to this site** (when the current site isn't linked yet)
- **Pin** / **Unpin**
- **Edit…**: service, account, group and linked sites
- **Move to group** (when you have groups)
- **Delete…**: the account goes to **Recently deleted** for 30 days, and a backup copy is taken first. An **Undo** button appears right after deleting (see [[Backups and Recovery]])

## Groups and sorting

- Create groups when editing an account (**+ New group**) or on the manage page under **Accounts** → **Groups**. Up to 30 groups, names of 1–40 characters.
- Deleting a group does not delete accounts; they move to **Ungrouped**.
- **Sort** turns on sort mode: drag accounts, or use ↑ ↓ to move them. Drop on another group's header to move an account there. Click **Done** when finished. The account for the current site always stays on top.

## Search and keyboard

The search field is focused when the popup opens.

| Key | Action |
| --- | --- |
| `/` or any letter | Go to search (letters are typed into it) |
| ↑ ↓ | Move between accounts |
| Enter | Copy the selected code |
| Shift+Enter | Fill the selected code into the page (linked sites only) |
| Esc | Clear the search; press again to close the popup |

## View modes

Set in **Preferences** → **Code view**:

| Mode | Behaviour |
| --- | --- |
| Normal | Codes are shown |
| Compact | A denser list |
| Hidden | Codes stay hidden; the eye icon shows one for 10 seconds, clicking copies |

You can also open claviger as a **Popup** (Small, Medium or Large), a **Window** or a **Side panel**. A window or side panel stays open when you copy a code. See [[Settings]].

## Filling a code into a page (autofill)

claviger fills a code only when you ask, only on **https** pages, and only for an account **linked to the page's site**. It checks the page again right before writing and never sends the secret to the page.

Three ways:

1. **Keyboard shortcut:** **Alt+Shift+O** ("Fill this site's 2FA code").
2. **Context menu:** right-click a code field and choose **Fill with claviger**.
3. **In the popup:** select the account and press **Shift+Enter**.

Notes:

- The shortcut and the context menu fill only when exactly one linked account matches the page. Otherwise the toolbar icon briefly shows **?**; if filling fails it shows **!**.
- If the vault is locked, the shortcut opens the popup so you can unlock.
- From the popup, if no field is found the code is copied instead ("No field found, code copied.").
- Linking trusts subdomains: an account linked to a site is offered on all its subdomains.
- You can change the shortcut at `chrome://extensions/shortcuts` in Chrome, or in Firefox via Add-ons → gear icon → **Manage Extension Shortcuts**.

## Locking

Click **Lock** in the popup header to lock at once. You can also assign a **Lock shortcut** (not assigned by default) the same way as the fill shortcut.
