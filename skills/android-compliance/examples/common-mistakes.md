# Common Android Play Store Rejection Mistakes

Real-world examples of rejections and their fixes.

## Target SDK Issues

### Target SDK Too Low

**Rejection message:**
> Your app currently targets API level 33. You must target API level 34 or higher to submit a new app or update an existing app.

**Cause:** App's targetSdkVersion is below the current requirement.

**Fix in build.gradle:**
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

**For Flutter (android/app/build.gradle):**
```groovy
android {
    compileSdkVersion 34
    defaultConfig {
        targetSdkVersion 34
    }
}
```

## Permission Issues

### Restricted Permission Without Declaration

**Rejection message:**
> Your app has been rejected because it uses a restricted permission (SMS/Call Log) without being a default handler. Please submit a declaration form.

**Cause:** App uses `READ_SMS`, `SEND_SMS`, `READ_CALL_LOG`, or similar without being default handler.

**Fix options:**
1. **If you need the permission:** Submit declaration form in Play Console
2. **If you don't need it:** Remove permission from manifest
3. **Use alternative API:** Many use cases can be handled differently

### Background Location Without Declaration

**Rejection message:**
> Your app requests ACCESS_BACKGROUND_LOCATION but hasn't submitted a declaration form explaining the use case.

**Fix:**
1. Go to Play Console > App content > Sensitive app permissions
2. Submit declaration form for background location
3. Explain user-facing feature requiring background location
4. May need to provide video demonstration

**If not truly needed, remove:**
```xml
<!-- Remove this line -->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

### Unused Permission in Manifest

**Rejection message:**
> Your app declares QUERY_ALL_PACKAGES permission but doesn't appear to use it for an approved use case.

**Fix:** Remove unused permissions:
```xml
<!-- Remove if not needed -->
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
```

**Search code for actual usage before removing.**

## Data Safety Issues

### Data Safety Section Not Completed

**Rejection message:**
> You must complete the Data safety section before you can publish your app.

**Fix:**
1. Go to Play Console > App content > Data safety
2. Complete questionnaire accurately
3. Declare all data types collected
4. Declare sharing practices
5. Declare security measures

### Data Safety Section Inaccurate

**Rejection message:**
> The information you provided in the Data safety section doesn't accurately represent your app's data practices.

**Common issues:**
- App collects device ID but didn't declare
- Third-party SDK collects analytics
- App shares data with advertising partners

**Fix:**
1. Review all SDKs for data collection
2. Check Firebase, analytics, ad SDKs
3. Update Data Safety section accurately

## Privacy Policy Issues

### Missing Privacy Policy

**Rejection message:**
> Your app doesn't have a privacy policy, which is required if your app collects personal or sensitive user data.

**Fix:**
1. Create privacy policy covering all data collection
2. Host on accessible URL (not Google Docs)
3. Add to Play Console listing
4. Add in-app access to policy

### Privacy Policy Link Broken

**Rejection message:**
> The privacy policy URL you provided isn't accessible.

**Fix:**
- Ensure URL is HTTPS
- Test link is accessible
- Not behind login
- Not a Google Doc (use proper hosting)

## Content Policy Issues

### App Contains Placeholder Content

**Rejection message:**
> Your app contains placeholder content that doesn't represent the actual app experience.

**Examples found:**
- "Lorem ipsum" text
- Default/stock images
- "Sample" or "Demo" content
- Incomplete features

**Fix:**
- Replace all placeholder content
- Remove incomplete features
- Use real content throughout

### Misleading Store Listing

**Rejection message:**
> Your app's store listing is misleading. Screenshots don't match actual app, or description claims features not present.

**Fix:**
- Update screenshots to show actual app
- Remove claims about features not implemented
- Ensure description is accurate

## WebView/Minimum Functionality

### Web Wrapper Rejection

**Rejection message:**
> Your app doesn't provide sufficient value beyond a website. Apps that are primarily WebView wrappers without additional native functionality are not appropriate for Google Play.

**Fix options:**
1. Add native features:
   - Push notifications
   - Offline mode
   - Widget support
   - Device features (camera, location)
2. Native navigation/UI beyond WebView
3. Consider Progressive Web App instead

### Duplicate App

**Rejection message:**
> Your app provides a duplicate experience. We don't allow multiple apps with the same content and user experience.

**Fix:**
- Differentiate from existing apps
- Add unique features
- Target different use case

## Signing Issues

### Debug Signing in Release

**Rejection message:**
> Your APK is signed with a debug key. Production releases must be signed with a production key.

**Fix in build.gradle:**
```groovy
signingConfigs {
    release {
        storeFile file("release-key.jks")
        storePassword System.getenv("KEYSTORE_PASSWORD")
        keyAlias "mykey"
        keyPassword System.getenv("KEY_PASSWORD")
    }
}

buildTypes {
    release {
        signingConfig signingConfigs.release
    }
}
```

### Missing 64-bit Support

**Rejection message:**
> Your app does not have a 64-bit version. All apps must provide 64-bit versions.

**Fix:**
```groovy
android {
    defaultConfig {
        ndk {
            abiFilters 'armeabi-v7a', 'arm64-v8a', 'x86', 'x86_64'
        }
    }
}
```

For Flutter:
```
flutter build appbundle
```
(App bundles automatically include all architectures)

## Ad Policy Violations

### Deceptive Ads

**Rejection message:**
> Your app contains deceptive ads that mimic system notifications or other app interfaces.

**Fix:**
- Remove fake close buttons
- Don't disguise ads as content
- Clearly label sponsored content

### Interstitial Frequency

**Rejection message:**
> Your app shows ads too frequently, interfering with app usage.

**Fix:**
- Don't show ads immediately on app launch
- Allow dismissal of interstitials
- Don't show ads after every action
- Implement reasonable frequency capping

## Device Compatibility

### Missing Device Features Declaration

**Rejection message:**
> Your app requires [feature] but doesn't declare it in manifest. App may crash on devices without this feature.

**Fix:**
```xml
<!-- Declare required features -->
<uses-feature android:name="android.hardware.camera" android:required="true" />

<!-- Or make optional -->
<uses-feature android:name="android.hardware.camera" android:required="false" />
```

### Incorrect Screen Support

**Rejection message:**
> Your app doesn't properly support various screen sizes.

**Fix:**
```xml
<supports-screens
    android:smallScreens="true"
    android:normalScreens="true"
    android:largeScreens="true"
    android:xlargeScreens="true"
    android:anyDensity="true" />
```

## Code Issues

### Crash on Startup

**Rejection message:**
> Your app crashes on launch on [device/Android version].

**Common causes:**
- Missing null checks
- SDK version-specific APIs without checks
- Missing permissions at runtime
- Missing dependencies

**Fix:**
1. Test on multiple Android versions
2. Use version checks for new APIs
3. Handle permissions at runtime
4. Check crash reports in Play Console

### Background Execution Issues

**Rejection message:**
> Your app performs excessive background activity, draining battery.

**Fix:**
- Use WorkManager for background tasks
- Minimize wake locks
- Respect Doze mode
- Use foreground service properly with notification
