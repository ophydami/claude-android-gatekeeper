---
name: fix
description: Fix a specific Android compliance issue with guided assistance
argument-hint: "[issue-id or category]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
---

# Fix Android Compliance Issue

Guide the user through fixing a specific Play Store compliance issue.

## Arguments

Accept one of:
- **Issue ID** from scan results (e.g., `target-sdk-low`, `permission-unused`)
- **Category** (e.g., `permissions`, `target-sdk`, `data-safety`)

## Fix Process

### 1. Identify the Issue

Parse the argument to determine what needs fixing:

**Issue IDs:**
- `target-sdk-low` - Update targetSdkVersion
- `permission-unused-[name]` - Remove unused permission
- `permission-restricted-[name]` - Handle restricted permission
- `permission-no-runtime` - Add runtime permission request
- `storage-legacy` - Update to scoped storage
- `signing-debug` - Configure release signing
- `proguard-missing` - Add ProGuard rules
- `64bit-missing` - Add 64-bit support
- `placeholder-content` - Remove placeholder content

**Categories:**
- `permissions` - All permission issues
- `sdk` - SDK version issues
- `build` - Build configuration issues
- `content` - Content/placeholder issues

### 2. Show Current State

Display the current problematic configuration:

```
## Current State

**File:** `path/to/file`
**Issue:** [Description of what's wrong]

Current content:
```[language]
[Current code/config]
```
```

### 3. Explain the Problem

Provide context on why this is a problem:

```
## Why This Causes Rejection

- **Policy:** [Google Play Policy reference]
- **Rejection Message:** "[Typical rejection message]"
- **Impact:** [What happens if not fixed]
```

### 4. Show the Fix

Present the solution:

```
## Solution

[Explanation of what needs to change]

Updated content:
```[language]
[Fixed code/config]
```
```

### 5. Apply Fix

Ask for confirmation, then apply the fix:

1. Confirm with user before making changes
2. Use Edit tool to update the file
3. Show diff of changes made
4. Verify fix was applied correctly

### 6. Validate Fix

After applying:

1. Re-check the specific issue
2. Confirm it's resolved
3. Check for any new issues introduced
4. Suggest running full scan to verify

## Common Fixes Reference

### Target SDK Low

**Update app/build.gradle:**
```groovy
android {
    compileSdkVersion 34

    defaultConfig {
        targetSdkVersion 34
    }
}
```

**For Expo (app.json):**
```json
{
  "expo": {
    "android": {
      "targetSdkVersion": 34,
      "compileSdkVersion": 34
    }
  }
}
```

Or use expo-build-properties plugin.

### Remove Unused Permission

**Remove from AndroidManifest.xml:**
```xml
<!-- Remove this line -->
<uses-permission android:name="android.permission.UNUSED_PERMISSION" />
```

Verify permission is truly unused by searching codebase.

### Add Runtime Permission Request

**Add to Activity/Fragment:**
```kotlin
private fun requestCameraPermission() {
    when {
        ContextCompat.checkSelfPermission(
            this, Manifest.permission.CAMERA
        ) == PackageManager.PERMISSION_GRANTED -> {
            // Permission granted, proceed
            openCamera()
        }
        shouldShowRequestPermissionRationale(Manifest.permission.CAMERA) -> {
            // Show explanation
            showRationaleDialog()
        }
        else -> {
            // Request permission
            requestPermissionLauncher.launch(Manifest.permission.CAMERA)
        }
    }
}

private val requestPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted ->
    if (isGranted) {
        openCamera()
    } else {
        showPermissionDeniedMessage()
    }
}
```

### Update Storage Permissions

**For Android 13+ compatibility:**
```xml
<!-- Remove or limit old permissions -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="29" />

<!-- Add new granular permissions -->
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
<uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
<uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
```

### Configure Release Signing

**In app/build.gradle:**
```groovy
signingConfigs {
    release {
        storeFile file(System.getenv("KEYSTORE_PATH") ?: "release.keystore")
        storePassword System.getenv("KEYSTORE_PASSWORD")
        keyAlias System.getenv("KEY_ALIAS")
        keyPassword System.getenv("KEY_PASSWORD")
    }
}

buildTypes {
    release {
        signingConfig signingConfigs.release
        minifyEnabled true
        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
    }
}
```

### Add ProGuard Rules

**In proguard-rules.pro:**
```proguard
# Keep application classes
-keep class com.company.appname.** { *; }

# React Native (if applicable)
-keep class com.facebook.react.** { *; }
-keep class com.facebook.hermes.** { *; }

# Common libraries
-keep class com.google.gson.** { *; }
-keep class retrofit2.** { *; }
-keep class okhttp3.** { *; }
```

### Add 64-bit Support

**In app/build.gradle:**
```groovy
android {
    defaultConfig {
        ndk {
            abiFilters 'armeabi-v7a', 'arm64-v8a', 'x86', 'x86_64'
        }
    }
}
```

Or better, use App Bundle which includes all architectures:
```bash
./gradlew bundleRelease
```

### Handle Restricted Permission

For background location, guide through declaration:

```
## Required Steps

1. Ensure you have a user-facing feature requiring background location
2. Go to Play Console > App content > Sensitive app permissions
3. Click "Start declaration" for Background location
4. Fill out:
   - Core app functionality description
   - Why background access is needed
   - What user sees (may need video)
5. Submit declaration
```

If not truly needed:
```xml
<!-- Remove background location -->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

## Output Format

```
## Fixing: [Issue Name]

### Current State
[Show current problematic state]

### Problem
[Explain why this causes rejection]

### Solution
[Show the fix]

### Changes Applied
[Show diff or summary of changes]

### Verification
✅ Issue resolved
[Any additional notes]

### Next Steps
- Run `/android-gatekeeper:scan` to verify all issues fixed
- [Any additional recommendations]
```
