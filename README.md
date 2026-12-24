# BEITONG English Patch

[Русский](README.ru.md) · [Install](#install) · [Restore](#restore)

Switch the **Chinese Windows app** for BEITONG controllers to English, including the menu opened by the AI button. This unofficial patch leaves controller firmware and saved profiles alone.

**[Download the patch from Releases](https://github.com/DryContact/BEITONG-English-Patch/releases)**

Under **Assets**, choose `BEITONG-English-Patch-v3.2-DryContact.zip`. The **Source code** links contain the project documentation. You need the ZIP with the installer.

| Patch 3.2 | Compatibility |
| --- | --- |
| App build | `20261222` and recognized copies of `20261202`, `20261125` and `20261111` |
| Controller pages | Includes KP70 AI, KP70 6D, KP70 C1–C5, KP40E and Pangu |
| PC | Windows 10 or 11, Windows PowerShell 5.1, .NET Framework 4.8, 800 MB free on the app drive |

The installer opens in **English**. Select **Русский** in the top right to use the installer in Russian. Both options install the same **English** translation. Coverage varies by page. Images, news and online posts may still contain Chinese text. Voice recognition keeps its original language.

## Install

[View the installer](docs/installer.png) · [Russian interface](docs/installer-ru.png)

1. Let updates finish. Exit all copies of BEITONG from the system tray near the clock.
2. Verify the ZIP’s SHA-256 against the checksum in the release, then extract the ZIP and open `BEITONG-English-Patch.exe`. The installer is unsigned. Keep Windows protection enabled.
3. Click **Find BEITONG**. If several copies appear, match the path to the **Target** in your usual shortcut’s properties. You can also use **Select betopgame.exe…**.
4. Select the row marked **Compatible**. Click **Install patch**, check the folder and build, then confirm.
5. Start BEITONG as usual. Where a globe appears, select **English**. **Ctrl+Alt+E** toggles the main window’s translation.

![KP70 C1 virtual preview with all eleven tabs in English](docs/kp70-c1.png)

## Restore

Exit BEITONG from the tray, open the installer, select the same folder and click **Restore original**. Keep the backups created by the installer. Restore returns the original interface for the current build.

**Automatic app updates** are optional. Use **Disable updates** or **Enable updates** to change this setting. Installing or restoring the translation keeps this choice. A future app update may require a new patch.

## Help

- **Unsupported** can mean a different app or AI panel version. Check the build before continuing.
- **Path error** during installation? Check the selected folder. A short local installation path can help.
- **Only the main window changed?** If the AI panel step failed, correct the reported problem and retry or use Restore.
- **Still stuck?** Open an issue with your controller model, app build, patch version and exact error. Please hide usernames, full paths and serial numbers.

Built by [DryContact](https://github.com/DryContact) with help from OpenAI Codex.

This project is independent and unaffiliated with BEITONG.
