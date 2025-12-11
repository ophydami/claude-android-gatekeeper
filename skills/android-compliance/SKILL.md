---
name: Android Compliance
description: This skill should be used when the user asks about "Play Store rejection", "Android compliance", "AndroidManifest.xml", "Google Play policies", "Android app rejected", "target SDK", "Android permissions", "data safety section", "Play Console", or mentions preparing an Android app for Google Play Store submission. Provides comprehensive knowledge of Google Play Developer Policies and rejection prevention.
version: 1.0.0
---

# Google Play Store Compliance

Comprehensive guidance for ensuring Android apps pass Google Play Store review. Covers all major policy violations, framework-specific configurations, and fix patterns.

## Framework Detection

Identify the project framework by checking for these files:

| Framework | Detection Files |
|-----------|-----------------|
| Expo | `app.json` with "expo" key, `app.config.js`, `eas.json` |
| React Native | `android/` dir + `package.json` with "react-native" |
| Flutter | `pubspec.yaml` with "flutter" SDK, `android/app/` |
| Capacitor | `capacitor.config.ts`, `android/app/src/main/` |
| Cordova | `config.xml` with widget xmlns, `platforms/android/` |
| Unity | `ProjectSettings/ProjectSettings.asset` |
| .NET MAUI | `*.csproj` with `<UseMaui>true</UseMaui>` |
| Native | `app/build.gradle` without above markers |

## Critical Files to Check

### Always Required
- **AndroidManifest.xml** - App configuration, permissions, components
- **build.gradle** (app level) - SDK versions, signing config

### Framework-Specific Locations

**Expo:**
- `app.json` / `app.config.js` - Main configuration
- `android/app/src/main/AndroidManifest.xml` - Generated after prebuild
- `eas.json` - Build configuration

**React Native:**
- `android/app/src/main/AndroidManifest.xml`
- `android/app/build.gradle`
- `android/gradle.properties`

**Flutter:**
- `android/app/src/main/AndroidManifest.xml`
- `android/app/build.gradle`
- `pubspec.yaml`

## Key Policy Categories

### 1. Target SDK Requirements (Critical)

**Current Requirements (2024):**
- New apps: Target API 34 (Android 14) minimum
- Updates: Target API 34 minimum
- Wear OS: Target API 33 minimum

**Check in build.gradle:**
```groovy
android {
    compileSdkVersion 34
    defaultConfig {
        targetSdkVersion 34
        minSdkVersion 21  // or higher
    }
}
```

### 2. Permissions Policy

**Dangerous Permissions Requiring Justification:**
- `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE`
- `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`
- `ACCESS_BACKGROUND_LOCATION`
- `CAMERA`
- `RECORD_AUDIO`
- `READ_CONTACTS` / `WRITE_CONTACTS`
- `READ_CALENDAR` / `WRITE_CALENDAR`
- `READ_CALL_LOG` / `WRITE_CALL_LOG`
- `READ_SMS` / `SEND_SMS`
- `CALL_PHONE`
- `BODY_SENSORS`

**Restricted Permissions (Require Declaration Form):**
- `SMS` and `CALL_LOG` permissions - Only for default handler apps
- `ACCESS_BACKGROUND_LOCATION` - Must justify background need
- `QUERY_ALL_PACKAGES` - Must explain why needed
- `MANAGE_EXTERNAL_STORAGE` - File manager apps only

**Permission Best Practices:**
- Request only permissions actually used
- Request at runtime, not just manifest
- Explain why permission is needed before requesting
- Handle denial gracefully

### 3. User Data Policy

**Privacy Policy Requirements:**
- Must have accessible privacy policy
- Must disclose all data collection
- Must explain data usage
- Link in Play Console and app

**Data Safety Section:**
- Required for all apps
- Must accurately describe:
  - Data collected
  - Data shared
  - Security practices
  - Data deletion options

**Data Types to Declare:**
- Personal info (name, email, phone, address)
- Financial info (payment, purchase history)
- Location (precise, approximate)
- Contacts
- User content (photos, videos, files)
- App activity
- Device identifiers

### 4. Ads Policy

**Requirements:**
- Ads must be appropriate for content rating
- No deceptive ads (fake close buttons, etc.)
- Interstitial ads must be dismissible
- No ads that interfere with app usage
- Disclose ad personalization

**Ad SDK Compliance:**
- Use Google-certified ad SDKs for families
- Ensure COPPA compliance for kids apps
- No behavioral advertising in kids apps

### 5. Families Policy (Apps for Children)

**If targeting children:**
- No behavioral advertising
- No third-party login except specific cases
- Limited API/SDK usage
- Appropriate content only
- Parental gate for external links
- Teacher Approved program compliance

### 6. Content Policies

**Prohibited Content:**
- Sexual content
- Violence and dangerous activities
- Hate speech
- Gambling (real money, without license)
- Illegal activities
- Impersonation
- Malware/deceptive behavior

**Content Rating:**
- Complete IARC questionnaire accurately
- Update if content changes
- Match rating to actual content

### 7. App Functionality

**Minimum Requirements:**
- App must be stable (no crashes)
- Core functionality must work
- No broken features
- No placeholder content

**Deceptive Behavior:**
- No hidden functionality
- No misleading claims
- No fake system warnings
- No unauthorized data collection

## AndroidManifest.xml Requirements

### Package and Version
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.company.appname">

    <!-- Version managed in build.gradle -->
</manifest>
```

### Permission Declarations
```xml
<!-- Only include permissions you actually use -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.CAMERA" />

<!-- For background location, add this attribute -->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION"
    android:maxSdkVersion="29" />
```

### Feature Declarations
```xml
<!-- Declare required features -->
<uses-feature android:name="android.hardware.camera" android:required="true" />

<!-- Or optional features -->
<uses-feature android:name="android.hardware.camera" android:required="false" />
```

### Application Configuration
```xml
<application
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:supportsRtl="true"
    android:theme="@style/AppTheme"
    android:networkSecurityConfig="@xml/network_security_config">

    <!-- Activities, services, receivers, providers -->
</application>
```

## build.gradle Configuration

### App-Level build.gradle
```groovy
android {
    compileSdkVersion 34

    defaultConfig {
        applicationId "com.company.appname"
        minSdkVersion 21
        targetSdkVersion 34
        versionCode 1
        versionName "1.0.0"
    }

    buildTypes {
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            signingConfig signingConfigs.release
        }
    }
}
```

### Signing Configuration
```groovy
signingConfigs {
    release {
        storeFile file("keystore.jks")
        storePassword System.getenv("KEYSTORE_PASSWORD")
        keyAlias "key0"
        keyPassword System.getenv("KEY_PASSWORD")
    }
}
```

## Common Framework Issues

### Expo
- Missing `android.permissions` in app.json
- Target SDK not set in app.json
- Package name mismatch

### React Native
- Outdated gradle version
- Missing ProGuard rules for libraries
- Debug signing in release

### Flutter
- Plugin permissions not in manifest
- Wrong namespace configuration
- Kotlin version conflicts

## Scan Checklist

When scanning an Android project, verify:

1. [ ] Target SDK is 34 or higher
2. [ ] Only necessary permissions declared
3. [ ] Dangerous permissions have runtime requests
4. [ ] No restricted permissions without justification
5. [ ] No placeholder content
6. [ ] Privacy policy accessible
7. [ ] Data safety section matches actual collection
8. [ ] App signing configured for release
9. [ ] ProGuard/R8 rules complete
10. [ ] No deprecated APIs

## Additional Resources

### Reference Files

For detailed information, consult:
- **`references/rejection-categories.md`** - All Google Play policies with examples
- **`references/framework-configs.md`** - Framework-specific configuration details
- **`references/permission-requirements.md`** - Complete permission reference

### Example Files

Working examples in `examples/`:
- **`compliant-manifest.example`** - Properly configured AndroidManifest.xml
- **`common-mistakes.md`** - Real rejection scenarios and fixes
