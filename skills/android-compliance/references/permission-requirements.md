# Android Permission Requirements Reference

Complete reference for Android permissions, runtime requests, and Google Play requirements.

## Permission Types

### Normal Permissions (Auto-granted)

These are granted at install time:
- `INTERNET`
- `ACCESS_NETWORK_STATE`
- `ACCESS_WIFI_STATE`
- `BLUETOOTH`
- `BLUETOOTH_ADMIN`
- `NFC`
- `VIBRATE`
- `WAKE_LOCK`
- `SET_ALARM`
- `RECEIVE_BOOT_COMPLETED`
- `FOREGROUND_SERVICE`

### Dangerous Permissions (Runtime Request Required)

Must request at runtime with user consent:

| Permission Group | Permissions |
|------------------|-------------|
| **CALENDAR** | `READ_CALENDAR`, `WRITE_CALENDAR` |
| **CAMERA** | `CAMERA` |
| **CONTACTS** | `READ_CONTACTS`, `WRITE_CONTACTS`, `GET_ACCOUNTS` |
| **LOCATION** | `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `ACCESS_BACKGROUND_LOCATION` |
| **MICROPHONE** | `RECORD_AUDIO` |
| **PHONE** | `READ_PHONE_STATE`, `READ_PHONE_NUMBERS`, `CALL_PHONE`, `ANSWER_PHONE_CALLS`, `READ_CALL_LOG`, `WRITE_CALL_LOG`, `ADD_VOICEMAIL`, `USE_SIP`, `PROCESS_OUTGOING_CALLS` |
| **SENSORS** | `BODY_SENSORS` |
| **SMS** | `SEND_SMS`, `RECEIVE_SMS`, `READ_SMS`, `RECEIVE_WAP_PUSH`, `RECEIVE_MMS` |
| **STORAGE** | `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_AUDIO` |

### Restricted Permissions (Declaration Required)

**SMS and Call Log:**
- `READ_SMS`, `SEND_SMS`, `RECEIVE_SMS`
- `READ_CALL_LOG`, `WRITE_CALL_LOG`

Only for default SMS/phone apps. Requires declaration form.

**Background Location:**
- `ACCESS_BACKGROUND_LOCATION`

Requires declaration form and user-facing feature justification.

**Package Visibility:**
- `QUERY_ALL_PACKAGES`

Requires declaration form explaining why you need to see all apps.

**Manage Storage:**
- `MANAGE_EXTERNAL_STORAGE`

For file managers only. Requires declaration form.

## Runtime Permission Request

### Request Flow

```kotlin
// Check if permission granted
if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
    != PackageManager.PERMISSION_GRANTED) {

    // Should show rationale?
    if (ActivityCompat.shouldShowRequestPermissionRationale(this, Manifest.permission.CAMERA)) {
        // Show explanation to user
        showRationaleDialog()
    } else {
        // Request permission
        ActivityCompat.requestPermissions(this,
            arrayOf(Manifest.permission.CAMERA),
            CAMERA_REQUEST_CODE)
    }
}
```

### Handle Result

```kotlin
override fun onRequestPermissionsResult(
    requestCode: Int,
    permissions: Array<String>,
    grantResults: IntArray
) {
    when (requestCode) {
        CAMERA_REQUEST_CODE -> {
            if (grantResults.isNotEmpty() && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                // Permission granted
                openCamera()
            } else {
                // Permission denied
                showPermissionDeniedMessage()
            }
        }
    }
}
```

## AndroidManifest.xml Permission Syntax

### Basic Permission

```xml
<uses-permission android:name="android.permission.CAMERA" />
```

### Permission with SDK Limit

```xml
<!-- Only request on SDK 29 and below -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="29" />
```

### Required Feature Declaration

```xml
<!-- Requires camera hardware -->
<uses-feature android:name="android.hardware.camera" android:required="true" />

<!-- Optional camera (app works without) -->
<uses-feature android:name="android.hardware.camera" android:required="false" />
```

## Permission by Feature

### Camera

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera" android:required="false" />
<uses-feature android:name="android.hardware.camera.autofocus" android:required="false" />
```

### Location

```xml
<!-- Foreground only -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<!-- Background (requires declaration form) -->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

### Storage (Android 10+)

```xml
<!-- For Android 10+ -->
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
<uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
<uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />

<!-- Legacy (Android 9 and below) -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="29" />
```

### Bluetooth

```xml
<!-- Android 12+ -->
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />

<!-- Legacy -->
<uses-permission android:name="android.permission.BLUETOOTH"
    android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN"
    android:maxSdkVersion="30" />
```

### Push Notifications (Android 13+)

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

## Google Play Declaration Forms

### Background Location Declaration

**Required information:**
1. Feature description requiring background location
2. User benefit explanation
3. Video demonstration (may be required)
4. Why foreground-only won't work

**Common approved use cases:**
- Fitness tracking during workouts
- Navigation apps
- Family safety apps
- Delivery driver apps

### SMS/Call Log Declaration

**Required information:**
1. Why you need default handler status
2. Video showing app as default handler
3. Explanation of core functionality

**Approved use cases:**
- Replacement SMS apps
- Call blocking apps
- Carrier apps

### QUERY_ALL_PACKAGES Declaration

**Required information:**
1. Why you need to see all packages
2. Core functionality explanation

**Approved use cases:**
- Backup/restore apps
- Device management apps
- File managers
- Launchers

## Data Safety Section Requirements

### Data Types to Declare

**Personal Info:**
- Name
- Email address
- User IDs
- Address
- Phone number

**Financial Info:**
- User payment info
- Purchase history
- Credit score
- Salary info

**Location:**
- Approximate location
- Precise location

**App Activity:**
- Page views
- In-app search history
- Installed apps
- Other user-generated content

**Device Info:**
- Device or other IDs

### Declaration Requirements

For each data type, declare:
1. **Collection**: Is data collected?
2. **Sharing**: Is data shared with third parties?
3. **Purpose**: Why is data collected/shared?
4. **Optional**: Is collection optional?
5. **Processing**: Is data processed ephemerally?

### Purposes

- App functionality
- Analytics
- Developer communications
- Advertising or marketing
- Fraud prevention, security, compliance
- Personalization
- Account management

## Permission Best Practices

### DO:

1. **Request permissions only when needed**
   - Don't request at app start
   - Request when feature is used

2. **Explain why permission is needed**
   - Show rationale before requesting
   - Use clear, user-friendly language

3. **Handle denial gracefully**
   - App should work (partially) without permission
   - Don't repeatedly prompt

4. **Use minimum required permissions**
   - Coarse location if fine not needed
   - Scoped storage instead of full storage

5. **Respect permission revocation**
   - Check permission before each use
   - Handle revocation gracefully

### DON'T:

1. **Block app if permission denied** (unless truly required)
2. **Request all permissions at startup**
3. **Repeatedly ask after denial**
4. **Use permissions you don't need**
5. **Store sensitive data without permission**

## Scoped Storage (Android 10+)

### Recommended Approach

```kotlin
// Use MediaStore for images/videos/audio
val contentValues = ContentValues().apply {
    put(MediaStore.Images.Media.DISPLAY_NAME, "image.jpg")
    put(MediaStore.Images.Media.MIME_TYPE, "image/jpeg")
}

val uri = contentResolver.insert(
    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
    contentValues
)
```

### Legacy Support

```xml
<!-- Only for Android 9 and below -->
<application
    android:requestLegacyExternalStorage="true">
```

This is ignored on Android 11+.

## Target SDK Permission Changes

### Android 13 (API 33)
- `POST_NOTIFICATIONS` required for notifications
- Granular media permissions

### Android 12 (API 31)
- Bluetooth permissions split
- Approximate location option

### Android 11 (API 30)
- One-time permissions
- Auto-reset permissions
- Scoped storage enforced

### Android 10 (API 29)
- Background location separate permission
- Scoped storage introduced
