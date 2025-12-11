---
name: scan
description: Scan Android project for Play Store compliance issues and rejection risks
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

# Google Play Store Compliance Scan

Perform a comprehensive scan of the Android project for potential Play Store rejection issues.

## Scan Process

### 1. Detect Framework

Identify the project framework by checking for these markers:

| Check | Framework |
|-------|-----------|
| `app.json` with "expo" key | Expo |
| `package.json` with "react-native" + `android/` | React Native |
| `pubspec.yaml` with flutter SDK | Flutter |
| `capacitor.config.ts` or `capacitor.config.json` | Capacitor |
| `config.xml` with widget xmlns | Cordova |
| `ProjectSettings/ProjectSettings.asset` | Unity |
| `*.csproj` with `<UseMaui>true</UseMaui>` | .NET MAUI |
| `android/app/build.gradle` without above | Native Android |

Report the detected framework to the user.

### 2. Locate Critical Files

Based on detected framework, find these files:

**Expo:**
- `app.json` or `app.config.js`
- `android/app/src/main/AndroidManifest.xml` (after prebuild)
- `android/app/build.gradle`
- `eas.json`

**React Native:**
- `android/app/src/main/AndroidManifest.xml`
- `android/app/build.gradle`
- `android/build.gradle`
- `android/gradle.properties`

**Flutter:**
- `android/app/src/main/AndroidManifest.xml`
- `android/app/build.gradle`
- `pubspec.yaml`

**Native/Others:**
- `**/AndroidManifest.xml`
- `**/build.gradle`

### 3. Run Compliance Checks

Execute each check category and track issues:

#### A. Target SDK Check (Critical)
- [ ] `targetSdkVersion` is 34 or higher
- [ ] `compileSdkVersion` is 34 or higher
- [ ] `minSdkVersion` is reasonable (21+)

**Location to check:**
```groovy
// In app/build.gradle
android {
    compileSdkVersion 34
    defaultConfig {
        targetSdkVersion 34
    }
}
```

#### B. Permission Audit

**Check AndroidManifest.xml for:**
- [ ] No unused permissions declared
- [ ] Dangerous permissions have runtime request code
- [ ] No restricted permissions without justification:
  - `READ_SMS`, `SEND_SMS`, `RECEIVE_SMS`
  - `READ_CALL_LOG`, `WRITE_CALL_LOG`
  - `ACCESS_BACKGROUND_LOCATION`
  - `QUERY_ALL_PACKAGES`
  - `MANAGE_EXTERNAL_STORAGE`

**Search codebase for permission requests:**
- `requestPermissions`
- `shouldShowRequestPermissionRationale`
- Ensure runtime request for dangerous permissions

#### C. Storage Permissions (Android 10+)

Check for proper scoped storage usage:
- [ ] Not using `WRITE_EXTERNAL_STORAGE` without `maxSdkVersion="29"`
- [ ] Using `READ_MEDIA_*` permissions for Android 13+
- [ ] Not relying on `requestLegacyExternalStorage`

#### D. App Completeness
Search for:
- "Lorem ipsum" strings
- "TODO" in user-visible strings
- Test URLs or API endpoints
- Placeholder images
- Debug/test build configurations

#### E. Data Safety Readiness
Check for data collection that needs declaring:
- Analytics SDKs (Firebase, Mixpanel, etc.)
- Advertising SDKs
- Location usage
- Contact access
- Device ID collection
- User account data

#### F. Ad SDK Compliance
If ads detected:
- [ ] Using certified ad SDK
- [ ] Proper ad configuration
- [ ] No deceptive ad practices

#### G. Build Configuration
**build.gradle checks:**
- [ ] Release build type configured
- [ ] Signing config for release
- [ ] ProGuard/R8 enabled for release
- [ ] No debug flags in release

#### H. Export Configuration
- [ ] App supports 64-bit (arm64-v8a, x86_64)
- [ ] Proper ABI splits or universal APK/AAB

#### I. Framework-Specific Checks

**Expo:**
- [ ] `android.package` set in app.json
- [ ] Target SDK configured (expo-build-properties)
- [ ] Permissions in android.permissions array

**React Native:**
- [ ] Gradle version appropriate
- [ ] ProGuard rules for all libraries
- [ ] No Hermes/JSC conflicts

**Flutter:**
- [ ] Plugin permissions in manifest
- [ ] Namespace configured (AGP 8+)
- [ ] Kotlin version compatible

### 4. Generate Report

Categorize findings by severity:

**🔴 Critical** (will likely cause rejection):
- Target SDK below 34
- Restricted permissions without declaration
- Missing privacy policy
- App crashes/instability

**🟠 Warning** (may cause rejection):
- Unused permissions
- Incomplete Data Safety
- Placeholder content
- Missing runtime permission requests

**🟡 Info** (best practice):
- ProGuard optimization
- App bundle vs APK
- Modern permission patterns

### 5. Output Format

Present results in this format:

```
## Android Compliance Scan Results

**Framework:** [Detected Framework]
**Package:** [Application ID]
**Target SDK:** [Current target]

### 🔴 Critical Issues ([count])

#### 1. [Issue Title]
- **Location:** `path/to/file:line`
- **Policy:** [Google Play Policy reference]
- **Issue:** [Description]
- **Fix:** [How to fix]

### 🟠 Warnings ([count])
[Same format]

### 🟡 Info ([count])
[Same format]

### ✅ Passed Checks
- [List of checks that passed]

### Data Safety Checklist
Based on scan, these data types may need declaring:
- [ ] [Data type 1]
- [ ] [Data type 2]

### Summary
- Critical: X issues
- Warnings: X issues
- Info: X items
- **Recommendation:** [Overall assessment]
```

### 6. Provide Fix Commands

After the report, suggest:
- Run `/android-gatekeeper:fix [issue-id]` to fix specific issues
- Run `/android-gatekeeper:check-framework [framework]` for framework-specific deep dive
