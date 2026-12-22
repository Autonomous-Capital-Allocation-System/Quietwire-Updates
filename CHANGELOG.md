# Quietwire changelog

## 1.1.0
- **Choose which machines keep which folders**: tray > Folders... shows every folder and every machine; tick or untick, read what will happen, save. Unticked machines move their copy to the Quietwire trash (30 days) only after checking another machine has every file.
- **Recent files**: the tray menu lists the newest files; click to open, or show them in Explorer/Finder. A full Recent page too.
- **Safety nets**: pause one folder on one machine; large deletions are held for you to confirm; "Find empty leftover folders".
- **Moves**: moving a folder renames it on the other machines (no re-download), and no empty folder is left behind.
- Send a whole folder to another dock, choose where dropped files go, and a tray line that says "Everything is up to date" or what is waiting.
- Silent install (`/VERYSILENT /NOLAUNCH`) finishes; version shows in the exe's properties.
- Free update for 1.0 owners. 1.0 and 1.1 machines keep syncing together.

## 1.0.0
- First full release: code-signed Windows and macOS builds, signed in-app updates (new feed v1/latest.json), licensing with a 7-day trial, sturdier sync (retries, stall watchdog, offline deletes, folder deletes), no log upload to Tailscale. Linux is not part of 1.0.0.

## 0.12.1
- **Fix: sync loop / notification storm**: a file received from another dock could be mistaken for a new local change and bounced between docks indefinitely (caused by filesystem timestamp rounding), firing a notification on every hop for hours. Quietwire now tracks the exact on-disk time and the peer's time separately, so a synced file is recognised and never re-sent, re-fetched or re-announced.
- A given version of a file is now announced at most once.

## 0.12.0
- **Quieter by default**: desktop notifications for incoming files are now off by default, on new installs and upgrades alike. Turn them back on any time from the tray.
- **Tray: Suppress notifications**: a checkbox in the tray menu controls the popups. Checked = silent.
- **Tray: Notification history**: opens an in-app page listing everything that moved through the dock - added, synced, downloaded, deleted, moved, suspended, resumed, updates and access changes - newest first.
- Update-check notifications are unchanged.

## 0.11.0-beta.2
- **Reboot resilience**: an installed dock keeps its identity and dock name across reboots and restarts. It waits for your network to come up instead of timing out, and only asks you to re-authenticate if the node key was actually revoked or expired - and even then it keeps your existing dock name. No more re-entering an auth key or re-naming after a routine reboot.
- **Fix**: desktop notifications for new files now show **Quietwire** as the sender instead of "DefaultAppName".

## 0.11.0-beta.1
- **Suspend / Resume**: the owner can pause a dock in place (nothing moves in or out) and resume it later, without uninstalling. Survives reboots.

## 0.10.0-beta.1
- **In-app updates**: Check for updates, then update in place.
- **Move detection**, a **per-dock storage limit**, **Apply access to all docks**, and a published disclosure/reporting policy.

## 0.9.1-beta.1
- **Apply to all docks** in the access panel copies this dock's lists to every other dock.

## 0.9.0-beta.1
- **Access lists** per dock: read / change / delete-and-administer, by login, `tag:x`, or `node:x`. Set in the wizard or from the page footer (**access**). Empty = everyone on your network.
- Page footer shows your own identity; rename/access controls appear only for callers with delete rights.

## 0.8.1-beta.1
- Security: Host-header allowlist on every listener (DNS-rebinding defense); desktop-notification text is sanitized before display.

## 0.8.0-beta.1
- **Trash**: deleting a file or folder (from the page, or via sync from another dock) moves it to a trash kept for 30 days. Restore from the page; empty trash to purge.
- **Security**: cross-site request protection on every dock page; the local page and setup wizard are protected by a per-session token so other users or processes on the same machine cannot reach them; paths that cross a symlink are refused.

## 0.7.0-beta.1
- **Folders sync**: subfolders at any depth, empty folders, folder renames and deletes.
- Drag a whole folder onto the dock page to upload it with its structure.
- Hidden files, Thumbs.db/desktop.ini, Office lock files and symlinks are skipped on purpose.

## 0.6.2-beta.1
- Fix: renaming or quickly deleting a file in a shared folder could leave a stale copy on other docks (and get pushed back). Deletes now cover unsettled files, peers pull only settled files, and delete records are exchanged so everything converges.

## 0.6.1-beta.1
- Fix: Open Drop Folder on Windows opened Documents when the folder path used forward slashes.

## 0.6.0-beta.1
- **Shared folder mode** (on by default): every dock's folder converges to the
  same contents. Newest copy wins; deletes propagate; offline docks catch up.
- **Check for Updates** in the tray menu (Windows, macOS); `--check-update` on Linux.
- Dashboard: "shared folder" status line; per-file send hidden in shared mode.

## 0.5.1-beta.1
- **Local dock page**: the tray's Open Dock Page now opens a loopback address that
  works on the dock machine itself, even without the Tailscale client — files,
  other docks, check for updates and rename all available locally.

## 0.5.0-beta.1
- **Rename a dock in place** from the footer (and a `--rename` flag). Reuses the
  dock's Tailscale identity, so the device is renamed rather than recreated — no
  stale entries to clean up.

## 0.4.0-beta.1
- **Check for updates** in the dock footer, plus a visible version number.
- **Automatic recovery** when a dock's Tailscale identity is revoked (deleted
  from the admin console) â€” the dock reopens the setup wizard instead of hanging.
- First bundled **PDF user guide** (Tailscale setup, install, usage, FAQ).

## 0.3.1-beta.1
- Upgrades always find the existing config (per-user install location); no more
  duplicate dock identities or re-run wizards on update.
- Working diagnostic log on Windows GUI builds.

## 0.3.0-beta.1
- **Dock-to-dock send**: push a file from one dock straight to another; bytes
  travel machine-to-machine over the tailnet.
- **Dock discovery**: each dock page lists the other docks on your network.
- **Tailnet HTTPS**: padlocked `https://<dock>.<tailnet>.ts.net/` when HTTPS
  certificates are enabled in the Tailscale admin console.

## 0.2.0-beta.1
- Tray / menu-bar app, silent background running, start-at-login.
- Windows `.exe` and macOS `.dmg` installers.
- Delete files, quick text notes, arrival notifications.

## 0.1.0
- Initial single-node drop dock: browser to machine, machine to browser.
