# Install and update on Windows

[简体中文](INSTALL.md) · [Overview](README.en.md)

[GitHub releases](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases) · [CNB releases](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases)

1. Use 64-bit Windows with Microsoft Edge WebView2 and .NET Framework 4.8. Select the latest Windows Stable release and download its Setup-x64.exe attachment.
2. To verify a manual download, compare the SHA-256 reported by PowerShell Get-FileHash with the release notes. Save your work, then run setup directly.
3. New installations use %LOCALAPPDATA%\GES2953 by default and create desktop and Start menu shortcuts. Upgrades retain the current folder, layouts, themes, shortcuts and personal backgrounds. If a file is busy, close the application and retry. The installer includes the launcher video and poster.
4. Start offline to arrange the dashboard. Under Options → Comms, select Local Only and enable Game Telemetry. Enable actions only for controls and debug info only for performance data. Enter your own passphrase and connect to 127.0.0.1:2942. See Connection guide in the launcher.
5. Open Updates & history from the launcher or dashboard. Choose daily, twice daily or manual checks. Stable is the default. Beta is opt-in. Each download source operates independently. The viewer verifies releases before opening setup.
6. The uninstaller keeps your profile by default. Clear the checkbox and confirm to erase this account's profile.

## Android companion

1. Update the Windows app to 1.4.0 or later. Install the Android.apk attachment on a phone or tablet running Android 8 or newer with System WebView 111 or newer.
2. Use the same trusted LAN or connect a data cable and enable USB tethering on the phone. Tethering may use mobile data.
3. Open Android display at the bottom of the PC launcher or click the monitor and phone icon in the dashboard sidebar. Enable Allow LAN access and generate a pairing code. Tap Scan to pair on the phone within two minutes. Keep the code private. The phone does not need your game passphrase.
4. Keep the Windows app running and connected to the game. Paired displays are read-only by default. Choose Current Location in Add Module and configure arrival titles and voice in companion settings.
5. **Optional Ship Controls** require Windows app 1.4.2 and Android app 1.1.0 or later. Enable Game Telemetry Actions under Options → Comms in the game. On the PC, open Android display → Paired devices and allow Ship Controls for your phone. On the phone, add Ship Controls from the component list. Available actions depend on the game. Revoke control at any time from the PC.
6. **Automatic updates**. On 1.1.0 or earlier, install 1.1.1 or later over the existing app once. In Companion → Updates & history, select daily (default), twice daily or manual checks. While the app is open, updates can download automatically over unmetered connections. Tap Install after verification and approve the Android system prompts.

An independent, unofficial fan project by GES2953. Not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Free non-commercial use only. The installer includes licensing and third-party notices.
