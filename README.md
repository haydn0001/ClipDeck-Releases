# ClipDeck

Find Twitch clips, organize footage and turn a moment into a vertical video in Shorts Studio.

## Update warning on 2.0 or 2.0.1?

**[Download the corrected Windows installer](https://github.com/haydn0001/ClipDeck-Releases/releases/download/v2.0.2/ClipDeck-2.0.2-Windows-x64.msi)**

If ClipDeck stopped at the final integrity and version checks, close the warning and quit ClipDeck from the Windows system tray. Run the linked MSI once over your existing installation. Then open **ClipDeck** from Start and confirm **2.0.2** in Settings. You can keep your saved clips, folders and preferences.

Both earlier MSI editions look for a filename missing the x64 suffix. Their built-in updater cannot install the repair. ZIP users can still use **Update & restart** directly.

## Download for Windows

**[Get the latest release](https://github.com/haydn0001/ClipDeck-Releases/releases/latest)**

Select one Windows x64 package under **Assets**. No GitHub account or invitation is required.

| Package | How to start |
| --- | --- |
| **Windows installer (.msi)** | Quit ClipDeck! from the tray. Run the installer, then open **ClipDeck** from Start. |
| **Portable (.zip)** | Extract the entire ZIP into a folder you can write to. Open **ClipDeck!.exe** and keep the App folder and version.txt beside it. |

The two **Source code** archives added automatically by GitHub contain the repository documentation. Choose one of the two ClipDeck Windows files to get the app.

## Pin ClipDeck to the Windows taskbar

Starting with 2.0.1, the default app window uses Microsoft WebView2. The installer creates a **ClipDeck** shortcut in Start. If you use the portable edition, open **Settings → Add ClipDeck to Start** first and keep the extracted folder in place.

Press the Windows key, search for **ClipDeck**, right-click the result and choose **Pin to taskbar**. If you have a previous browser pin, you can unpin it separately. The version is in Settings.

To switch back to a browser window, change **Settings → App window** and reopen ClipDeck. External links have a separate setting.

## Updates

ClipDeck checks at launch and every six hours while it runs. A bell appears above Settings when a new version is available. Finish editing and select **Update & restart**. Closing the update panel during the download lets you restart later. The portable copy stays portable.

Use **Settings → Software updates** to check manually or turn off automatic checks. The app checks the public release and verifies the downloaded file against GitHub's SHA-256 before applying it. No GitHub sign-in is needed.

## Before opening

This independent Windows build is unsigned. Scan your download with Windows Security. If security software flags a file, leave it blocked. Back up your library before upgrading and check **Start with Windows** afterward if you use it.

Both packages store personal settings in the current Windows user profile. Fresh installs start empty. Optional integrations such as Twitch alerts may require their own sign-in. See **START-HERE.txt** and the included licenses for details.
