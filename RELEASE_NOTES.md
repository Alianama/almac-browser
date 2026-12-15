## 🔑 Passwords: sync through Google Drive
- **Settings › Vault folder** in Almac Passwords: click **Google Drive (default)** to keep the vault in `My Drive/Almac Passwords` (Google Drive for Desktop), or **Choose folder…** to pick any folder (another Drive account, iCloud Drive…). **This Mac only** moves it back.
- The vault stays encrypted with your master password. Google only stores the encrypted file.
- Changes made on another Mac are merged entry by entry (the most recent edit wins), and deleted passwords don't come back from older copies.
- If the folder already has a vault (from another Mac), Almac uses that one. Unlock it with its master password.

## 📋 Passwords table
- New **almac://passwords** page (or **Table view** in the Passwords window): all your logins in a spreadsheet-style table. Edit any cell directly; it saves when you move to another cell.
- **Groups**: give each password a group (Work, Personal, Client A…) and filter by group. Logins Almac saves for you get the name of the profile you signed in from.
- Passwords stay hidden until you click their cell.

## 🛠 Fixes
- Changing the master password while the vault was locked could empty the vault. Fixed.

## Install (first time)
**macOS:** download the `.dmg` (**arm64** for Apple Silicon, **x64** for Intel), open it, and drag **Almac Browser** to **Applications**.
Apple has not notarized Almac, so macOS blocks it the first time ("damaged" or "cannot be opened"). Run this once in Terminal:
```
xattr -dr com.apple.quarantine "/Applications/Almac Browser.app"
```
Or open **System Settings › Privacy & Security** and click **Open Anyway**.

**Windows:** download `Almac-Browser-1.3.17-win-x64.exe` and run it. It installs for your user account, with no admin rights needed.
The installer is not code-signed yet, so Windows SmartScreen shows "Windows protected your PC". Click **More info**, then **Run anyway**.

You only need these steps after you download Almac from the internet. In-app updates don't need them.

## Update
**Check for Updates…** → **Update & Restart** (macOS: **Almac Browser** menu; Windows: **Ctrl+K** › "Check for updates").

🤖 Generated with [Claude Code](https://claude.com/claude-code)
