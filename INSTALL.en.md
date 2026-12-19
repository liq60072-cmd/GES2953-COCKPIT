# Install and update on Windows

[简体中文](INSTALL.md) · [Overview](README.en.md)

[GitHub releases](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases) · [CNB releases](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases)

1. Use 64-bit Windows with Microsoft Edge WebView2 and .NET Framework 4.8. Select the latest Windows Stable release and download its Setup-x64.exe attachment.
2. To verify a manual download, compare the SHA-256 reported by PowerShell Get-FileHash with the release notes. Save your work, then run setup directly.
3. Setup detects the previous installation and asks Cockpit to exit. If a file is busy, close the application and retry. Existing layouts, themes, shortcuts and personal backgrounds are retained. Windows 1.4.1 and later include the launcher video and poster.
4. Start offline to arrange the dashboard. Under Options → Comms, select Local Only and enable Game Telemetry. Enable actions only for controls and debug info only for performance data. Enter your own passphrase and connect to 127.0.0.1:2942. See Connection guide in the launcher.
5. Open Updates & history from the launcher or dashboard. Choose daily, twice daily or manual checks. Stable is the default. Beta is opt-in. Each download source operates independently. The viewer verifies releases before opening setup.
6. The uninstaller keeps your profile by default. Clear the checkbox and confirm to erase this account's profile.

## Android companion

1. Update the Windows app to 1.4.0 or later. Install the Android.apk attachment on a phone or tablet running Android 8 or newer with System WebView 111 or newer.
2. Use the same trusted LAN or connect a data cable and enable USB tethering on the phone. Tethering may use mobile data.
3. Click the monitor and phone icon in the PC sidebar. Enable read-only LAN access and generate a pairing code. Tap Scan to pair on the phone within two minutes. Keep the code private. The phone does not need your game passphrase.
4. Keep the Windows app running and connected to the game. The companion displays telemetry and cannot control your ship. Choose Current Location in Add Module and configure arrival titles and voice in companion settings.

An independent, unofficial fan project by GES2953. Not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Free non-commercial use only. The installer includes licensing and third-party notices.
