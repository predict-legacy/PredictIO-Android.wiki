## Integration Steps
Please follow these steps in order to integrate PredictIO SDK in your project.

In order to use the library (Gradle dependency)
- Add the following to your project level build.gradle:
```gradle 
allprojects {
    repositories {
        maven { url 'https://dl.bintray.com/predict-io/maven/' }
    }
}
```
- Add this to your app build.gradle:
```gradle
dependencies {
    compile 'com.google.android.gms:play-services-location:9.0.1'
    compile 'com.google.android.gms:play-services-base:9.0.1'
    compile 'io.predict:predict-io:3.0.0'
}
```
>  NOTE: If you are using some other libraries of play-service other than the mentioned above, must use of same version i-e 9.0.1, otherwise there is a high possibility of getting errors.

- Once this is done Override the onCreate() Method of Application class and pass the implementation of io.predict.PredictIOInterface interface to PredictIO Sdk using following method:  
```java 
 public class YOUR_APPLICATION_CLASS extends Application implements PredictIOInterface {

    @Override
    public void onCreate() {
    super.onCreate();
    //PredictIO SDK code
    PredictIO predictIO = PredictIO.getInstance(getApplicationContext());
    // This notifies sdk that app is initialised, this is important for the performance of the detection.
    predictIO.setAppOnCreate(this);
    // set this to get event callbacks
    predictIO.setListener(this);	        		
        
    //Your app code..
    }
  }
```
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

### How to Use:
#### Overview
* Start predict.io - Start getting call backs from predict.io. 
* Stop predict.io - Stop getting call backs from predict.io.

#### Details
##### Start predict.io
This starts predict.io if the API-Key is set, otherwise it returns an error in activationFailed(int errorCode) callback.  
```java
 PredictIO instance = PredictIO.getInstance(context);  
 // To enable in full precision mode  
 instance.enableFullPrecision(true);  
 // To start the tracker
 instance.start();
```
##### Stop predict.io
```java
 // To stop tracker
 PredictIO.getInstance(context).stop();
```
