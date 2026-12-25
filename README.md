# OnaQuest

A free, lightweight device manager for Meta Quest.

Manage your headset, transfer files, install applications and create backups directly from your Windows PC. No ads, subscriptions or OnaQuest account required.

## Video Introduction

<a href="https://youtu.be/nZJgzLC4Cx4">
  <img src="OnaQuest%20intro%20with%20centered%20play%20button.png" width="500" alt="Play OnaQuest introduction">
</a>

## Downloads

[Download OnaQuest from GitHub Releases](https://github.com/yubishatnawi-hub/OnaQuest/releases)

| Download | Who should use it? |
|---|---|
| ARM64 | Snapdragon Windows laptops |
| x64 | Intel and AMD Windows computers |
| Portable ZIP | Users who prefer an extracted application folder |
| QuestHub Wireless APK | Optional wireless debugging shortcut for your headset |
| Source Code | Developers who want to inspect or modify OnaQuest |

## Features

- USB and wireless connectivity
- Dual-pane file manager
- Drag-and-drop file transfers
- APK installation and application management
- Application backups and restoration
- ZIP and RAR extraction
- Custom transfer destinations
- Transfer progress and recovery
- ADB shell and Logcat console
- Light and dark modes
- Studio and Commander layouts
- Native Windows ARM64 and x64 support

## Getting Started

### 1. Download OnaQuest

Download the correct Windows version for your computer and open it. Extract the ZIP first if using the portable version.

### 2. Prepare your headset

Enable Developer Mode on your Meta Quest.

In OnaQuest, open Connect and install Android Platform Tools if prompted.

### 3. Connect using USB

Connect your headset using a USB data cable and accept the USB debugging prompt inside the headset.

Your device should appear in OnaQuest.

### 4. Connect wirelessly

Install the optional QuestHub Wireless APK on your headset using a compatible sideloading tool, or use the built-in shortcut installer while connected.

Open QuestHub Wireless Debugging from Unknown Sources.

Enable Wireless Debugging and select Pair device with pairing code.

Enter the IP address, pairing port and six-digit code into OnaQuest. After pairing, use the connection port to connect.

Both devices must be on the same trusted network.

## Important Information

- The Quest shortcut is optional for USB connections.
- Wireless pairing and connection ports may be different.
- Some features depend on Quest firmware and device permissions.
- Keep important files backed up before modifying or deleting them.
- Only install trusted APKs and restore applications you have permission to use.
- The Windows builds are currently unsigned.
- OnaQuest is not affiliated with Meta.

## Privacy

OnaQuest is designed to process files locally. It does not require an OnaQuest account or include advertising or telemetry.

Keep personal backups private, as they are not encrypted.

## AI Disclosure

OnaQuest is an independent project created with significant assistance from AI, including AI-generated code, interface design and documentation.

Although the application has undergone testing, bugs and compatibility issues may still exist. Some device configurations have only been tested through simulation.


## Feedback and Bug Reports

[Report an issue or suggest a feature](https://github.com/yubishatnawi-hub/OnaQuest/issues)

When reporting an issue, include your headset model, OnaQuest version, Windows architecture and a description of the problem.

## Credits

OnaQuest was developed using Go, WebView2, Android Debug Bridge and 7-Zip.

Formerly known as QuestHub.
