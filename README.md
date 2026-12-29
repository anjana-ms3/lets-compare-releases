# DiffGrid

**Compare folders and files side by side, on your computer or directly on your server.**

DiffGrid is a desktop app for Windows, macOS and Linux. It shows what differs between two copies of a project, such as your local code and the live website, and lets you bring them back into line one file or one change at a time.

[**Download the latest version**](https://github.com/anjana-ms3/lets-compare-releases/releases/latest)

![Two folders compared side by side, with a status for every file](screenshots/1-folders.png)

*The screenshots on this page use made-up sample data.*

## What it does

- **Folder compare:** every file is marked Changed, Left newer, Right newer, Only left or Only right.
- **File compare:** changes are highlighted line by line and word by word, with syntax colouring for common languages.
- **Servers:** compare and copy over SFTP, FTPS or plain FTP, without downloading the whole site first.
- **Order matching:** line up methods, functions, JSON keys or XML elements that were only moved around.
- **Full screen compare:** just the two files and their changes.
- **Safe copying:** confirmation before anything is written to a server, and undo for folder copies.
- **Light and dark themes**, or follow your system.

## Install

Get the file for your system from the [latest release](https://github.com/anjana-ms3/lets-compare-releases/releases/latest).

| System | File to download |
|---|---|
| Windows 10 and 11 (64-bit) | the `-setup.exe`, or the `.msi` |
| macOS (Apple silicon and Intel) | the `.dmg` |
| Ubuntu, Debian | the `.deb` |
| Fedora, RHEL | the `.rpm` |
| Other Linux | the `.AppImage` |

The installers are not yet signed, so your system may warn you the first time:

- **Windows:** choose **More info**, then **Run anyway**.
- **macOS:** drag DiffGrid to Applications and open it once. Then go to **System Settings → Privacy & Security** and choose **Open Anyway**.
- **Linux AppImage:** make it executable (`chmod +x` followed by the file name), then run it.

## Compare two folders

1. Click **Open left folder…** and **Open right folder…**. You can also drop two folders onto the window.
2. The names appear first. File contents are then compared in the background, and the indicator at the bottom turns green when it is done.
3. Click a file to open both copies side by side.
4. Point at a row and click its arrow to copy that file or folder to the other side.

| Status | Meaning |
|---|---|
| **Changed** | The contents differ. |
| **Left newer** / **Right newer** | The contents differ, and that side was modified later. |
| **Only left** / **Only right** | The file exists on one side only. |

### Narrow the list

Click a status at the top to show only those files, or type in **Find a file…**.

![The list narrowed to changed files](screenshots/2-changed-only.png)

- **Compare:** choose **All files**, or **Code files only** to skip images, archives, documents, binaries and `.git` folders.
- **Quick compare:** treat files with the same size and date as identical without reading them. This is much faster on a server.
- **Show identical:** hide or show the files that match.
- **Filters:** include or exclude paths by pattern (for example `*.log` or `target/**`), and ignore whitespace, letter case, blank lines or line endings.

## Compare two files

![Two PHP files compared, with changed and added lines highlighted](screenshots/3-file-compare.png)

- Differences are **red** on the left and **green** on the right. A darker shade marks lines that are new, and the exact characters that changed.
- Both panes scroll together, up and down and sideways.
- Copy a single line with the arrow beside it, or a whole block with the larger arrow.
- Edit either side directly, then click **Save**.
- Use **Previous change** and **Next change** (`Shift+F7` and `F7`), or click the marks on the outer edges.
- **Show only diffs** folds away the unchanged lines.
- **Full screen** hides everything but the two files. Press `Esc` to come back.
- You can also use the **Files** tab to open any two files, or paste text into either side.

### Match the order

When code has been moved around, a plain comparison shows far more differences than there really are. **Match method order** (PHP, Java), **Match function order** (Python, shell scripts), **Match key order** (JSON) and **Match element order** (XML) rearrange one side to follow the other, so only real differences stand out.

![Methods lined up in the same order on both sides](screenshots/4-match-order.png)

This view is read-only: your files are not changed. Order can matter in some XML, so check the original files before relying on the result.

## Connect to a server

1. Open the source list above either side and choose **Manage servers…**.
2. Click **Add server…** and enter the host, user name and password, or an SSH key for SFTP.
3. Pick the server from the source list, check the server's fingerprint the first time, and choose a folder.

![The form for adding a server](screenshots/5-add-server.png)

- When choosing a folder, double-click to open it, or type the path and press `Enter`.
- Passwords are kept in your system's keychain, not in the server list.
- If a server's identity changes later, DiffGrid warns you and does not sign in.
- Before anything is copied or saved to a server, DiffGrid asks you to confirm. The sync then runs in the background.
- Plain FTP sends your password and files **without encryption**. Use SFTP or FTPS when your server supports it.

## Keyboard shortcuts

On macOS use `⌘` where the table says `Ctrl`.

| Shortcut | Action |
|---|---|
| `F7` / `Shift+F7` | Next / previous change |
| `Ctrl+Z` | Undo |
| `Ctrl+Shift+Z` | Redo |
| `Ctrl+V` | Paste into the focused side |

Undo for folder copies lasts while the app is open.

## Dark theme

Choose **Light**, **Dark** or **System** from the gear at the bottom right.

![DiffGrid in the dark theme](screenshots/6-dark-theme.png)

## Good to know

DiffGrid is at an early stage. The Windows and Linux builds have not yet been tested by hand. Keep a backup of anything important before copying files over it, especially on a live server.
