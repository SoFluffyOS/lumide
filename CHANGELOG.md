# Lumide 0.27.0

Lumide speaks your language now, lives in your menu bar, and pops any pane out into a window of its own. And Windows gets an installer, Linux an AppImage.

### Enhancements

#### 🌍 Lumide in Your Language
- **[Lumide in your language](https://docs.lumide.dev/customization/language)**: Español, 日本語, 한국어, Português (Brasil), Русский, Українська, Tiếng Việt and 简体中文. Pick one in **Settings → General → Language**, and Lumide downloads it and switches at once, with your files, terminals and chats as they were.
- **[Translations](https://docs.lumide.dev/editor/translations)**: Translate a Flutter app's ARB files, or `lumide_l10n`, in a pane: a field per plural form of your language, placeholders as chips, checks as you type, and only the values you edit change on save. Agents translate through it as drafts you review. Also in your browser at translate.lumide.dev.

#### 🗂️ Files
- **Drag files out**: Drag files and folders from Files, C.O.R.G.I.'s changes or search results to Finder, Mail, Slack or any other app, and editor tabs too on Windows and Linux. On macOS, files in a remote or shared workspace download from the host as you drop them.

#### 🧩 Panes in Their Own Windows
- **[Pop-out windows](https://docs.lumide.dev/workspace/split-panes#pop-out-windows-macos)**: On macOS, drag any tab out of the window and it opens in a window of its own, still the same Lumide. Drag the tab back over the workspace to dock it. Settings, C.O.R.G.I., the SDK Manager, Plugins and Downloads open in windows of their own, and any other dialog can be dragged out into one.
- **Window places**: Each workspace's window opens where you left it, at its size.

#### 🔔 Lumide in the Menu Bar
- **[The Tray](https://docs.lumide.dev/workspace/tray)**: On macOS, Lumide in the menu bar, from any app: allow or deny what your agents ask, answer their questions, stop and restart runs, and let guests in. Pin any pane to it, live. Off by default: **Settings → General → Show in Menu Bar**.
- **Keep running in the menu bar**: Close the last window and Lumide leaves the Dock but keeps your agents running, one click away. The fox in the menu bar shows when they work, finish or need you.

#### 🪟 Windows
- **[Windows installer](https://docs.lumide.dev/getting-started/installation#windows)**: `Lumide-Setup-<version>.exe` installs Lumide for your user with no admin rights, adds it to the Start menu and to Installed apps, and keeps it up to date. The zip stays for those who prefer it.

#### 🐧 Linux
- **[AppImage](https://docs.lumide.dev/getting-started/installation#linux)**: `Lumide-Linux-<version>-<arch>.AppImage` runs Lumide from one file, and updates itself in place.

#### 🔒 Updates
- **Checked updates**: Lumide checks every update it downloads against the SHA-256 GitHub keeps for it, and installs nothing that doesn't match.
- **[Beta updates](https://docs.lumide.dev/getting-started/installation#in-app-updates)**: Turn on **Settings → General → Beta Updates** to get pre-releases first.
- **Daily update check**: A window you leave open for days still hears about a new version.
- **Safer updates**: **Install and Restart** quits the way closing the window does, saving your files and stopping agents first, and asks before stopping work that's still running. Every Lumide window closes for the update and opens again after it. On Windows and Linux, Lumide swaps its whole folder for the new one, so files a release dropped don't linger, and an update that fails keeps the version you had.

---
Visit [lumide.dev](https://lumide.dev) for more.
