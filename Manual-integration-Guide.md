## Manual Integration Steps
Please follow these steps in order to integrate predict.io in your project.

- Download [predict.io AAR](https://bintray.com/predict-io/maven/download_file?file_path=io%2Fpredict%2Fpredict-io%2F3.0.0%2Fpredict-io-3.0.0.aar) (_optional: extract AAR file for JAR_)
- [Add predict.io AAR library as a dependency](https://developer.android.com/studio/projects/android-library.html#AddDependency)
- Add this to your app build.gradle:
```
dependencies {
    compile 'com.google.android.gms:play-services-location:9.2.1'
    compile 'com.google.android.gms:play-services-base:9.2.1'
}
```
>  NOTE: If you are using some other libraries of play-service other than the mentioned above, must use of same version i-e 9.2.1, otherwise there is a high possibility of getting errors.


- Add following tags in **AndroidManifest.xml**  

**YOUR_API_KEY** provided with meta-data tag  
```xml 
<meta-data
            android:name="io.predict.sdk.API_KEY"
            android:value="YOUR_API_KEY" />
```
Google Play services version under Application tag in manifest i.e.
```xml 
<meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />
```
Permission tags
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="com.google.android.gms.permission.ACTIVITY_RECOGNITION" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```
Service tags
```xml 
<service
    android:name="io.predict.sdk.detection.services.PIOMainService"
    android:exported="false" />
<service
    android:name="io.predict.sdk.detection.services.PIOUtilService"
    android:exported="false" />
<service
    android:name="io.predict.sdk.detection.services.PIOLocationService"
    android:exported="false" />
<service
    android:name="io.predict.sdk.detection.services.PIOComService"
    android:exported="false" />
```
Receiver tags
```xml
<receiver android:name="io.predict.sdk.detection.receivers.PIOReceiver">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
        <action android:name="android.intent.action.AIRPLANE_MODE" />
        <action android:name="android.location.PROVIDERS_CHANGED" />
        <action android:name="android.net.wifi.STATE_CHANGE" />
        <action android:name="android.intent.action.ACTION_POWER_CONNECTED" />
        <action android:name="android.intent.action.ACTION_POWER_DISCONNECTED" />
        <action android:name="com.sonymobile.SUPER_STAMINA_SETTING_CHANGED" />
    </intent-filter>
    <intent-filter>
        <action android:name="android.intent.action.PACKAGE_REPLACED" />
        <data android:scheme="package" />
    </intent-filter>
</receiver>
```

_For a complete reference of the API, please check out our [API documentation and usage guide](https://github.com/predict-io/predict-io-android/wiki/API-Documentation-&-Usage-Guide)._