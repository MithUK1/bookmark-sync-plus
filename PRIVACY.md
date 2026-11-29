# Bookmarks Sync Plus: Privacy Policy

Last updated 29 November 2026.

Bookmarks Sync Plus is a browser extension (Chrome, Edge, Firefox) plus a Windows program, made by MithUK1 as an individual developer. This policy covers both. They work together on one computer.

## Summary

The product does not collect, send, sell or share any data. Your bookmarks move between your browsers through the program on the same computer and go nowhere else. There is no server, no account, no analytics and no advertising, and neither the extension nor the program makes network requests.

## Data handled

| Data | Why | Where it is kept | How long |
| --- | --- | --- | --- |
| Bookmarks (titles, web addresses, folder layout) in each browser you set up | To make every browser hold the same bookmarks | In the program's master list in `%LOCALAPPDATA%\BookmarkSync` on your computer | Until you delete them or use Remove all app data |
| Backup copies of each browser's bookmarks | So you can restore them | Bookmark files in the program's backup folder on your computer (changeable in Settings) | Kept 7 daily, 4 weekly, 12 monthly and 5 yearly by default, plus a copy before changes. Older ones are removed automatically |
| Settings (master browser, duplicate handling, startup, tray, backup folder, extra extension IDs) | To remember your choices | `config.json` in the program folder | Until you change or delete them |
| Sync status (which browsers connected and when, last result) | To show status in the program and toolbar popup | `state.json` in the program folder, and the extension's own browser storage | Until replaced by the next sync or removed |

The product does not read browsing history, open tabs, page contents, form data, cookies, passwords, location or any personal details. It reads only the bookmark tree that the browser gives it.

## Sharing

- Bookmarks pass between the extension and the program on the same computer using the browser's native messaging. They never leave the computer.
- Nothing is sent to the developer or to any third party.
- Nothing is sold, rented or used for advertising, profiling, credit decisions or any purpose other than keeping your bookmarks the same in every browser.
- The extension loads no remote code.
- If you use a browser's own account sync (for example a Google, Microsoft or Firefox account), that is run by the browser maker under their policy and is separate from this product.

## Permissions and why they are needed

- `bookmarks`: read the bookmarks and folders in the browser, and add, move, rename and remove them so every browser matches the master list.
- `nativeMessaging`: talk to the Bookmarks Sync Plus program installed on the same computer, which holds the master list and the backups. This is the only place bookmarks are sent.
- `storage`: keep the last sync result for the toolbar popup and the time the extension last reloaded itself.
- `alarms`: a safety check every 10 minutes in case a change notification from the program was missed.

No website (host) access is requested.

## Your control

- Delete backup files, or the backup folder, at any time.
- **Settings > Remove all app data** in the program unregisters it from the browsers, removes its shortcuts and sends its folder to the Recycle Bin.
- Remove the extension from a browser to stop it reading that browser's bookmarks. Bookmarks already in the browser stay as they are.

## Children

The product collects no personal information from anyone, including children.

## Changes

If this policy changes, the new version will be published at this address with the update that needs it.

## Contact

Questions or concerns: open an issue at https://github.com/MithUK1/bookmark-sync-plus/issues
