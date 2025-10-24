>flutter pub add local_auth
>flutter pub add pinput

Permissions:
android/app/src/main/AndroidManifest.xml :
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.USE_BIOMETRIC"/>
</manifest>

iOS Integration:
ios/Runner/info.plist :
<dict>
	...
	<key>NSFaceIDUsageDescription</key>
	<string>Why is my app authenticating using face id?</string>
</dict>

android/app/src/main/kotlin/com/example/biometrics/auth/MainActivity.kt :
package com.example.biometrics_auth

import io.flutter.embedding.android.FlutterFragmentActivity

class MainActivity : FlutterFragmentActivity(){}

use versions current - 1 for installation packages

local_auth: ^2.1.0

https://www.youtube.com/watch?v=WB0cHopumyg
