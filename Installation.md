# Installation

**Language:** English · [[Türkçe|Installation (TR)]]

Until the browser store listings are live, install claviger from the [latest GitHub release](https://github.com/oballi/claviger/releases/latest).

| Browser | Minimum version | Release file |
| --- | --- | --- |
| Chrome, Edge, Brave | 116 | `claviger-<version>-chrome.zip` |
| Firefox | 140 | `claviger-<version>-firefox.zip` |

## Chrome, Edge, Brave

1. Download `claviger-<version>-chrome.zip` and unzip it into a folder you will keep. The browser loads the extension from that folder.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Choose **Load unpacked** and select the folder.

**Keep the folder in the same place.** The extension's data is tied to it. If you move or rename the folder and load it again, the browser treats it as a different extension and your vault will not be there.

## Firefox

Until the add-on is signed on addons.mozilla.org, Firefox only accepts it as a **temporary add-on**, which is removed when Firefox closes.

1. Download `claviger-<version>-firefox.zip`.
2. Open `about:debugging#/runtime/this-firefox`.
3. Choose **Load Temporary Add-on** and select the zip.

Because the add-on is removed on every restart, keep an exported backup (see [[Backups and Recovery]]).

## Verify the download

Each release contains `SHA256SUMS.txt` with the checksums of the files. Compare it with the checksum of your download, for example:

```sh
sha256sum claviger-<version>-chrome.zip
```

## Updating to a new release

1. **Export a backup first:** manage page → **Backup** → **Export** → **Encrypted claviger backup** (see [[Import and Export]]).
2. **Chrome, Edge, Brave:** unzip the new release into the **same folder** (replace the old files), then click the reload button on the claviger card in `chrome://extensions`. Do not load it from a new folder: the extension's data is tied to the folder.
3. **Firefox:** load the new zip as a temporary add-on as above.
4. Open the popup and check that your accounts are there. If not, import your backup.

## From source

You need Node.js 22+ and pnpm 10.

```sh
pnpm install
pnpm --filter @claviger/extension build          # Chrome  → apps/extension/.output/chrome-mv3
pnpm --filter @claviger/extension build:firefox  # Firefox → apps/extension/.output/firefox-mv3
```

- **Chrome (116+):** `chrome://extensions` → **Developer mode** → **Load unpacked** → select `apps/extension/.output/chrome-mv3`.
- **Firefox (140+):** `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on** → select any file in `apps/extension/.output/firefox-mv3`.

To rebuild the exact Firefox package from a source archive and compare it with a release, see [docs/build-from-source.md](https://github.com/oballi/claviger/blob/main/docs/build-from-source.md). See also the [README](https://github.com/oballi/claviger#readme) and the release policy in [docs/versioning.md](https://github.com/oballi/claviger/blob/main/docs/versioning.md).

Next: [[Getting Started]]
