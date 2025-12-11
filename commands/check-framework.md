---
name: check-framework
description: Deep compliance check for a specific cross-platform framework
argument-hint: "[expo|flutter|react-native|capacitor|cordova|unity|maui|native]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

# Framework-Specific Deep Check for Android

Perform detailed compliance checking specific to the cross-platform framework being used.

## Supported Frameworks

- `expo` - Expo SDK projects
- `react-native` - React Native (non-Expo)
- `flutter` - Flutter projects
- `capacitor` - Ionic Capacitor
- `cordova` - Apache Cordova
- `unity` - Unity game engine
- `maui` - .NET MAUI
- `native` - Native Kotlin/Java

## Framework-Specific Checks

### Expo

**Configuration Files:**
- `app.json` or `app.config.js`
- `eas.json`
- `android/app/build.gradle` (post-prebuild)
- `android/app/src/main/AndroidManifest.xml`

**Checks:**

1. **Package Name**
   - [ ] `expo.android.package` is set
   - [ ] Matches Play Console application ID

2. **Target SDK Configuration**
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
   Or via expo-build-properties plugin:
   ```json
   {
     "plugins": [
       ["expo-build-properties", {
         "android": {
           "targetSdkVersion": 34,
           "compileSdkVersion": 34
         }
       }]
     ]
   }
   ```

3. **Permissions**
   - [ ] All permissions in `android.permissions` array
   - [ ] Runtime permissions handled by expo-*-permissions modules

4. **EAS Build**
   - [ ] `eas.json` has production profile
   - [ ] Android keystore configured
   - [ ] Build type is AAB for Play Store

5. **Expo SDK Version**
   - [ ] SDK version is recent and supported
   - [ ] No deprecated config properties

**Common Expo Issues:**
- Target SDK defaults to old version without expo-build-properties
- Permissions not properly configured for runtime request
- Wrong package name after ejecting/prebuilding

---

### React Native

**Configuration Files:**
- `android/app/src/main/AndroidManifest.xml`
- `android/app/build.gradle`
- `android/build.gradle`
- `android/gradle.properties`
- `android/gradle/wrapper/gradle-wrapper.properties`

**Checks:**

1. **Gradle Version**
   - [ ] Gradle wrapper version compatible with AGP
   - [ ] Android Gradle Plugin version supports target SDK 34
   ```groovy
   // android/build.gradle
   classpath("com.android.tools.build:gradle:8.1.0")
   ```

2. **SDK Versions**
   ```groovy
   // android/app/build.gradle
   android {
       compileSdkVersion 34
       defaultConfig {
           targetSdkVersion 34
           minSdkVersion 21
       }
   }
   ```

3. **Signing Configuration**
   - [ ] Release signing configured
   - [ ] Keystore file exists
   - [ ] Passwords in gradle.properties or env vars

4. **ProGuard Rules**
   - [ ] proguard-rules.pro has rules for all native modules
   - [ ] React Native rules included
   - [ ] Hermes rules if using Hermes

5. **New Architecture**
   - [ ] If using New Architecture, proper configuration
   - [ ] CMake/NDK properly configured

6. **Native Modules**
   - [ ] All native modules compatible with target SDK
   - [ ] Permissions for native modules in manifest

**Common React Native Issues:**
- Gradle/AGP version incompatibility
- Missing ProGuard rules causing crashes
- Native module permission conflicts

---

### Flutter

**Configuration Files:**
- `android/app/src/main/AndroidManifest.xml`
- `android/app/build.gradle`
- `android/build.gradle`
- `pubspec.yaml`
- `android/settings.gradle`

**Checks:**

1. **SDK Versions**
   ```groovy
   // android/app/build.gradle
   android {
       compileSdkVersion 34
       defaultConfig {
           targetSdkVersion 34
       }
   }
   ```

2. **Namespace (AGP 8+)**
   ```groovy
   android {
       namespace "com.company.appname"
   }
   ```

3. **Plugin Permissions**
   For each plugin in pubspec.yaml:
   - [ ] Check plugin README for Android permissions
   - [ ] Add permissions to AndroidManifest.xml

   Common plugins:
   - `camera` → CAMERA
   - `geolocator` → ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION
   - `permission_handler` → All declared permissions
   - `image_picker` → CAMERA, READ_EXTERNAL_STORAGE

4. **Kotlin Version**
   - [ ] Kotlin version compatible with plugins
   ```groovy
   // android/build.gradle
   ext.kotlin_version = '1.9.0'
   ```

5. **Multidex**
   - [ ] Enabled if method count exceeds limit
   ```groovy
   defaultConfig {
       multiDexEnabled true
   }
   ```

6. **Build Modes**
   - [ ] Release mode configured
   - [ ] Signing configured for release

**Common Flutter Issues:**
- Plugin permissions not added to manifest
- Namespace missing for AGP 8
- Kotlin version conflicts between plugins

---

### Capacitor

**Configuration Files:**
- `capacitor.config.ts` or `capacitor.config.json`
- `android/app/src/main/AndroidManifest.xml`
- `android/app/build.gradle`

**Checks:**

1. **App ID**
   ```typescript
   const config: CapacitorConfig = {
     appId: 'com.company.appname',  // Must match package
   };
   ```

2. **Native Features**
   - [ ] Uses Capacitor plugins for native features
   - [ ] Not just a WebView wrapper
   - Risk: Guideline 4.2 rejection

3. **Plugin Permissions**
   - [ ] Each Capacitor plugin has manifest entries
   - Check @capacitor/camera, @capacitor/geolocation, etc.

4. **SDK Versions**
   - [ ] build.gradle has target SDK 34
   - [ ] Variables in android/variables.gradle updated

5. **Capacitor Version Consistency**
   - [ ] All @capacitor packages same version
   - [ ] @capacitor/core matches @capacitor/android

**Common Capacitor Issues:**
- WebView-only rejection
- Plugin permissions missing
- Version mismatches between packages

---

### Cordova

**Configuration Files:**
- `config.xml`
- `platforms/android/app/src/main/AndroidManifest.xml`
- `platforms/android/app/build.gradle`

**Checks:**

1. **SDK Versions in config.xml**
   ```xml
   <platform name="android">
     <preference name="android-minSdkVersion" value="21"/>
     <preference name="android-targetSdkVersion" value="34"/>
     <preference name="android-compileSdkVersion" value="34"/>
   </platform>
   ```

2. **Plugin Compatibility**
   - [ ] All plugins support Android target SDK 34
   - [ ] Plugins not using deprecated APIs

3. **Native Features**
   - [ ] Uses native plugins
   - [ ] Not WebView-only app

4. **Gradle Version**
   - [ ] cordova-android version supports target SDK 34
   - [ ] Using cordova-android 12.0+

**Common Cordova Issues:**
- Outdated cordova-android platform
- Plugin incompatibility with new SDK
- WebView rejection

---

### Unity

**Configuration Files:**
- `ProjectSettings/ProjectSettings.asset`
- Generated Xcode/Gradle projects

**Checks:**

1. **Player Settings**
   - [ ] Target API level 34
   - [ ] Minimum API level 21+
   - [ ] Application identifier correct

2. **Scripting Backend**
   - [ ] IL2CPP for 64-bit requirement
   - [ ] ARM64 architecture included

3. **Permissions**
   - [ ] Camera, microphone permissions in Player Settings
   - [ ] Location permissions if needed

4. **Build Size**
   - [ ] Stripping level appropriate
   - [ ] Assets optimized

5. **Custom Gradle**
   - [ ] Custom gradle templates updated for SDK 34
   - [ ] AndroidManifest additions correct

**Common Unity Issues:**
- IL2CPP not enabled (missing 64-bit)
- Build size too large
- Custom gradle templates outdated

---

### .NET MAUI

**Configuration Files:**
- `Platforms/Android/AndroidManifest.xml`
- `*.csproj`

**Checks:**

1. **Project Configuration**
   ```xml
   <PropertyGroup Condition="$(TargetFramework.Contains('-android'))">
     <ApplicationId>com.company.appname</ApplicationId>
     <SupportedOSPlatformVersion>21.0</SupportedOSPlatformVersion>
   </PropertyGroup>
   ```

2. **Target Framework**
   - [ ] Using net8.0-android or later
   - [ ] Android target version correct

3. **Permissions**
   - [ ] All in Platforms/Android/AndroidManifest.xml

4. **Signing**
   - [ ] Keystore configured for release
   ```xml
   <PropertyGroup Condition="$(Configuration) == 'Release'">
     <AndroidSigningKeyStore>release.keystore</AndroidSigningKeyStore>
   </PropertyGroup>
   ```

**Common MAUI Issues:**
- Permissions in wrong location
- Target framework version issues
- Signing not configured

---

### Native (Kotlin/Java)

**Configuration Files:**
- `app/src/main/AndroidManifest.xml`
- `app/build.gradle` or `app/build.gradle.kts`
- `build.gradle`
- `settings.gradle`

**Checks:**

1. **Standard Compliance**
   - Run all checks from main scan

2. **Jetpack/AndroidX**
   - [ ] Using AndroidX libraries
   - [ ] No support library conflicts

3. **Material Design**
   - [ ] Using Material Components
   - [ ] Proper theme configuration

4. **Dependencies**
   - [ ] All dependencies current
   - [ ] No deprecated libraries

## Output Format

```
## Framework Deep Check: [Framework Name]

### Configuration Analysis
[Framework-specific configuration review]

### Issues Found

#### 🔴 Critical
[Critical framework-specific issues]

#### 🟠 Warning
[Framework-specific warnings]

#### 🟡 Recommendations
[Framework best practices]

### Framework-Specific Fixes
[Targeted fix instructions]

### Next Steps
- [Framework-specific recommendations]
```
