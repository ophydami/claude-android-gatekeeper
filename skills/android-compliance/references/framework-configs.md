# Framework-Specific Configuration Guide for Android

Detailed configuration requirements for each cross-platform framework targeting Android.

## Expo

### Configuration Files

**app.json / app.config.js:**
```json
{
  "expo": {
    "name": "App Name",
    "slug": "app-slug",
    "version": "1.0.0",
    "android": {
      "package": "com.company.appname",
      "versionCode": 1,
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#FFFFFF"
      },
      "permissions": [
        "CAMERA",
        "ACCESS_FINE_LOCATION"
      ],
      "config": {
        "googleMaps": {
          "apiKey": "YOUR_API_KEY"
        }
      }
    }
  }
}
```

**eas.json for build config:**
```json
{
  "build": {
    "production": {
      "android": {
        "buildType": "apk",
        "gradleCommand": ":app:assembleRelease"
      }
    }
  },
  "submit": {
    "production": {
      "android": {
        "serviceAccountKeyPath": "./google-service-account.json",
        "track": "internal"
      }
    }
  }
}
```

### Setting Target SDK in Expo

**app.json method (Expo SDK 50+):**
```json
{
  "expo": {
    "android": {
      "compileSdkVersion": 34,
      "targetSdkVersion": 34,
      "minSdkVersion": 21
    }
  }
}
```

**Config plugin method:**
```javascript
// app.config.js
export default {
  expo: {
    plugins: [
      [
        "expo-build-properties",
        {
          android: {
            compileSdkVersion: 34,
            targetSdkVersion: 34,
            minSdkVersion: 21
          }
        }
      ]
    ]
  }
};
```

### Common Expo Issues

1. **Target SDK too low**
   - Solution: Use expo-build-properties plugin

2. **Missing permissions**
   - Solution: Add to `android.permissions` array in app.json

3. **Package name mismatch**
   - Solution: Ensure `android.package` matches Play Console

4. **Build type issues**
   - Solution: Configure eas.json for AAB vs APK

## React Native

### Configuration Files

**android/app/src/main/AndroidManifest.xml:**
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.company.appname">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />

    <application
        android:name=".MainApplication"
        android:label="@string/app_name"
        android:icon="@mipmap/ic_launcher"
        android:allowBackup="false"
        android:theme="@style/AppTheme">

        <activity
            android:name=".MainActivity"
            android:label="@string/app_name"
            android:configChanges="keyboard|keyboardHidden|orientation|screenSize"
            android:windowSoftInputMode="adjustResize"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

**android/app/build.gradle:**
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

    signingConfigs {
        release {
            if (project.hasProperty('MYAPP_RELEASE_STORE_FILE')) {
                storeFile file(MYAPP_RELEASE_STORE_FILE)
                storePassword MYAPP_RELEASE_STORE_PASSWORD
                keyAlias MYAPP_RELEASE_KEY_ALIAS
                keyPassword MYAPP_RELEASE_KEY_PASSWORD
            }
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

**android/gradle.properties:**
```properties
# Signing config
MYAPP_RELEASE_STORE_FILE=my-release-key.keystore
MYAPP_RELEASE_KEY_ALIAS=my-key-alias
MYAPP_RELEASE_STORE_PASSWORD=*****
MYAPP_RELEASE_KEY_PASSWORD=*****

# Performance
org.gradle.jvmargs=-Xmx4g -XX:MaxMetaspaceSize=512m
android.useAndroidX=true
```

### Common React Native Issues

1. **Gradle version mismatch**
   - Check `android/gradle/wrapper/gradle-wrapper.properties`
   - Update distributionUrl to latest compatible version

2. **Missing ProGuard rules**
   - Add rules for libraries in `proguard-rules.pro`:
   ```
   -keep class com.facebook.react.** { *; }
   -keep class com.swmansion.** { *; }
   ```

3. **Native module permissions**
   - Check each native module's documentation
   - Add required permissions to AndroidManifest.xml

4. **Hermes issues**
   - Ensure Hermes enabled in build.gradle
   - Add Hermes ProGuard rules

## Flutter

### Configuration Files

**android/app/src/main/AndroidManifest.xml:**
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.company.appname">

    <uses-permission android:name="android.permission.INTERNET"/>

    <application
        android:label="appname"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleTop"
            android:theme="@style/LaunchTheme"
            android:configChanges="orientation|keyboardHidden|keyboard|screenSize|smallestScreenSize|locale|layoutDirection|fontScale|screenLayout|density|uiMode"
            android:hardwareAccelerated="true"
            android:windowSoftInputMode="adjustResize">
            <meta-data
                android:name="io.flutter.embedding.android.NormalTheme"
                android:resource="@style/NormalTheme"/>
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
        <meta-data
            android:name="flutterEmbedding"
            android:value="2"/>
    </application>
</manifest>
```

**android/app/build.gradle:**
```groovy
def localProperties = new Properties()
def localPropertiesFile = rootProject.file('local.properties')
if (localPropertiesFile.exists()) {
    localPropertiesFile.withReader('UTF-8') { reader ->
        localProperties.load(reader)
    }
}

def flutterRoot = localProperties.getProperty('flutter.sdk')
def flutterVersionCode = localProperties.getProperty('flutter.versionCode')
def flutterVersionName = localProperties.getProperty('flutter.versionName')

apply plugin: 'com.android.application'
apply plugin: 'kotlin-android'
apply from: "$flutterRoot/packages/flutter_tools/gradle/flutter.gradle"

android {
    namespace "com.company.appname"
    compileSdkVersion 34

    defaultConfig {
        applicationId "com.company.appname"
        minSdkVersion 21
        targetSdkVersion 34
        versionCode flutterVersionCode.toInteger()
        versionName flutterVersionName
    }

    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

### Common Flutter Issues

1. **Plugin permissions not added**
   - Manually add to AndroidManifest.xml
   - Common plugins needing permissions:
     - `camera` → CAMERA
     - `geolocator` → ACCESS_FINE_LOCATION
     - `image_picker` → CAMERA, READ_EXTERNAL_STORAGE

2. **Namespace not set (AGP 8+)**
   - Add `namespace` to build.gradle

3. **Kotlin version conflicts**
   - Set Kotlin version in android/build.gradle:
   ```groovy
   ext.kotlin_version = '1.9.0'
   ```

4. **Multidex issues**
   - Enable in build.gradle:
   ```groovy
   defaultConfig {
       multiDexEnabled true
   }
   ```

## Capacitor

### Configuration Files

**capacitor.config.ts:**
```typescript
import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.company.appname',
  appName: 'My App',
  webDir: 'dist',
  android: {
    allowMixedContent: false,
    captureInput: true,
    webContentsDebuggingEnabled: false
  }
};

export default config;
```

**android/app/src/main/AndroidManifest.xml:**
Standard Android manifest with Capacitor activity.

### Common Capacitor Issues

1. **WebView-only rejection**
   - Add native Capacitor plugins
   - Use @capacitor/push-notifications
   - Add native Android features

2. **Permissions not working**
   - Add to AndroidManifest.xml
   - Request at runtime with Capacitor Permissions API

3. **Capacitor version mismatch**
   - Keep all @capacitor packages at same version

## Cordova

### Configuration Files

**config.xml:**
```xml
<?xml version='1.0' encoding='utf-8'?>
<widget id="com.company.appname" version="1.0.0">
    <name>App Name</name>
    <description>App description</description>

    <platform name="android">
        <preference name="android-minSdkVersion" value="21"/>
        <preference name="android-targetSdkVersion" value="34"/>
        <preference name="android-compileSdkVersion" value="34"/>

        <config-file parent="/*" target="AndroidManifest.xml">
            <uses-permission android:name="android.permission.CAMERA"/>
        </config-file>
    </platform>
</widget>
```

### Common Cordova Issues

1. **Outdated SDK versions**
   - Update preferences in config.xml

2. **Plugin compatibility**
   - Update or replace deprecated plugins

3. **WebView rejection**
   - Add native plugins for device features

## Unity

### Configuration Files

**ProjectSettings/ProjectSettings.asset:**
```yaml
PlayerSettings:
  Android:
    minSdkVersion: 21
    targetSdkVersion: 34
    packageName: com.company.appname
```

### Common Unity Issues

1. **Large APK size**
   - Use APK expansion files
   - Enable code stripping

2. **64-bit requirement**
   - Build for ARM64

3. **Permissions in Player Settings**
   - Set in Unity Editor: Player Settings > Android

## .NET MAUI

### Configuration Files

**Platforms/Android/AndroidManifest.xml:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:allowBackup="true"
                 android:icon="@mipmap/appicon"
                 android:roundIcon="@mipmap/appicon_round"
                 android:supportsRtl="true">
    </application>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.INTERNET" />
</manifest>
```

**Project.csproj:**
```xml
<PropertyGroup Condition="$(TargetFramework.Contains('-android'))">
    <ApplicationId>com.company.appname</ApplicationId>
    <ApplicationVersion>1</ApplicationVersion>
    <ApplicationDisplayVersion>1.0</ApplicationDisplayVersion>
    <SupportedOSPlatformVersion>21.0</SupportedOSPlatformVersion>
</PropertyGroup>
```

### Common MAUI Issues

1. **Target framework issues**
   - Ensure correct TargetFramework in csproj

2. **Permissions location**
   - Add to Platforms/Android/AndroidManifest.xml
