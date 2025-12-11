# Android Gatekeeper

Scan your Android app for Google Play Store rejection risks before you submit. Get actionable fixes for compliance issues.

## Features

- **Full Compliance Scan** - Check all Google Play Developer Policies
- **Framework Support** - Native, Expo, React Native, Flutter, Capacitor, Cordova, Unity, .NET MAUI
- **Smart Detection** - Auto-detects your framework and checks relevant files
- **Guided Fixes** - Step-by-step instructions to resolve issues

## Commands

| Command | Description |
|---------|-------------|
| `/android-gatekeeper:scan` | Scan project for all compliance issues |
| `/android-gatekeeper:fix [issue]` | Fix a specific issue with guidance |
| `/android-gatekeeper:check-framework [name]` | Deep check for specific framework |

## What It Checks

### Google Play Policies

- **Spam & Minimum Functionality** - App too simple, duplicative content
- **User Data Policy** - Privacy policy, data safety section
- **Permissions Policy** - Unnecessary permissions, missing rationale
- **Malicious Behavior** - Background processes, battery drain
- **Families Policy** - Kids apps requirements
- **Ads Policy** - Deceptive ads, interstitial timing
- **Store Listing** - Metadata accuracy, screenshots

### Technical Requirements

- AndroidManifest.xml configuration
- Target SDK level (API 34+ required)
- Permissions declarations and rationale
- App signing configuration
- ProGuard/R8 rules
- Device compatibility declarations

### Framework-Specific

| Framework | Files Checked |
|-----------|--------------|
| Native | AndroidManifest.xml, build.gradle, proguard-rules.pro |
| Expo | app.json, app.config.js, eas.json |
| React Native | AndroidManifest.xml, build.gradle, MainApplication.* |
| Flutter | AndroidManifest.xml, build.gradle, pubspec.yaml |
| Capacitor | capacitor.config.ts, android/app/src/main/AndroidManifest.xml |
| Cordova | config.xml, platforms/android/AndroidManifest.xml |
| Unity | ProjectSettings/*.asset, AndroidManifest.xml |
| .NET MAUI | AndroidManifest.xml, *.csproj |

## Usage

```bash
# Full scan
/android-gatekeeper:scan

# Fix specific issue
/android-gatekeeper:fix target-sdk-too-low

# Framework-specific check
/android-gatekeeper:check-framework flutter
```

## Installation

Add this plugin to your Claude Code configuration or use:

```bash
claude --plugin-dir /path/to/android-gatekeeper
```

## License

MIT
