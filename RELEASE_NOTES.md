## 🚫 Hide YouTube Shorts
- New option to hide Shorts on YouTube: the Shorts shelves on the home page and in search, Shorts videos in lists, and the Shorts entries in the sidebar and on channel pages.
- Shorts links open in the normal video player.
- Turn it on or off from **Almi's house** (the Almi button in the sidebar) or **Settings › General**. Open YouTube tabs change right away, without reloading.

## ▶️ YouTube ad blocker warning
- When YouTube shows "Ad blockers violate YouTube's Terms of Service" and stops the video, Almac now loads the video again up to 2 times. If the video keeps playing behind the warning, Almac hides the warning.
- With the ad blocker **off**, YouTube ads now play normally with sound. Before, Almac still muted and skipped them.
- Ad block filter lists now update every day when you open Almac. Before, they never updated after the first download.

## Install (first time)
**macOS:** download the `.dmg` (**arm64** for Apple Silicon, **x64** for Intel), open it, and drag **Almac Browser** to **Applications**.
Apple has not notarized Almac, so macOS blocks it the first time ("damaged" or "cannot be opened"). Run this once in Terminal:
```
xattr -dr com.apple.quarantine "/Applications/Almac Browser.app"
```
Or open **System Settings › Privacy & Security** and click **Open Anyway**.

**Windows:** download `Almac-Browser-1.3.16-win-x64.exe` and run it. It installs for your user account, with no admin rights needed.
The installer is not code-signed yet, so Windows SmartScreen shows "Windows protected your PC". Click **More info**, then **Run anyway**.

You only need these steps after you download Almac from the internet. In-app updates don't need them.

## Update
**Check for Updates…** → **Update & Restart** (macOS: **Almac Browser** menu; Windows: **Ctrl+K** › "Check for updates").

🤖 Generated with [Claude Code](https://claude.com/claude-code)
