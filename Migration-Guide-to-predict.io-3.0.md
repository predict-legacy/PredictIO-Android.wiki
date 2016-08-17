predict.io 3.0 is a major release of the previously known ParkTAG SDK, an SDK used to build a parking app for Android. The new structure of the SDK, opens up a wide range of new use cases outside parking.

As a major release, following semantic versioning conventions, version 3.0 introduces several changes with its new architecture.

This guide is provided in order to ease the transition for existing applications using ParkTAG 2.x to the latest SDK version, as well as explain the new design and structure.

##Overview
- [Instantiate the SDK](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#instantiate-the-sdk)
- [Starting the SDK](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#starting-the-sdk)
- [Stop the SDK](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#stop-the-sdk)
- [Implementing the Listener](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#implementing-the-listener)
- [Listener Methods](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#listener-methods)
  - [Vacated Parking](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#vacated-parking)
  - [Vacated Parking Canceled](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#vacated-parking-canceled)
  - [Vehicle Parked Suspected](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#vehicle-parked-suspected)
  - [Vehicle Parked](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#vehicle-parked)
  - [Searching Parking](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#searching-parking)
  - [Did Update Location](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#did-update-location)
  - [Transportation Mode](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#transportation-mode)
  - [Activation Failed](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#activation-failed)
- [AndroidManifest Tags](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#androidmanifest-tags)
  - [Meta Data](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#meta-data)
  - [Service tags](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#service-tags)
  - [Receiver tags](https://github.com/predict-io/PredictIO-Android/wiki/Migration-Guide-to-predict.io-3.0/_edit#receiver-tags)

## Instantiate the SDK
To initiate the SDK and setting up the listener you used this so far: 
```java
Parktag parktag = Parktag.getInstance(getApplicationContext());
parktag.setAppOnCreate(this);
parktag.setListener(parktagInterfaceInstance);	
```
You have to update it to:
```java
PredictIO predictIO = PredictIO.getInstance(getApplicationContext());
predictIO.setAppOnCreate(this);
predictIO.setListener(predictIOListenerInstance);
```

## Starting the SDK
To start the SDK you used this so far:
```java
Parktag instance = Parktag.getInstance(context);
instance.start();
```
You have to update it to:
```java
PredictIO instance = PredictIO.getInstance(context);  
instance.start(PIOActivationListenerInstance);
```

## Stop the SDK
To stop the SDK you used this so far:
```java
Parktag.getInstance(context).stop();
```
You have to update it to:
```java
PredictIO.getInstance(context).stop();  
```

## Implementing the Listener
We've changed the listener of our SDK.
```java
ParktagInterface
```
You have to update it to:
```java
PredictIOListener
```

## Listener Methods 
We have changed the call back functions of the SDK. Instead of multiple parameters we are now using the new PIOTripSegment object that also includes the transportation mode. Please note that the transportation mode is provided in a separate SDK callback function. For more details on the PIOTripSegment [click here](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#piotripsegment). 

Below you find the list of changed functions and how to update them.

### Vacated Parking
If you used this so far:
```java
void vacatedParking(Location startLocation, long timeOfDetection, TransportMode transportMode)
```
You have to update it to:
```java
void departed(PIOTripSegment tripSegment)
```

### Vacated Parking Canceled
If you used this so far:
```java
void vacatedParkingCanceled()
```
You have to update it to:
```java
void departureCanceled()
```

### Vehicle Parked Suspected
If you used this so far:
```java
void vehicleParkedSuspected(Location parkedLocation, long startTime, long endTime, TransportMode transportMode)
```
You have update it to:
```java
void arrivalSuspected(PIOTripSegment tripSegment);
```

### Vehicle Parked
If you used this so far:
```java
void vehicleParked(Location parkedLocation, long startTime, long endTime, TransportMode transportMode)
```
You have to update it to:
```java
void arrived(PIOTripSegment tripSegment)
```

### Searching Parking
If you used this so far:
```java
void lookingForParking(Location location)
```
You have to update it to:
```java
void searchingInPerimeter(Location location)
```

###  Did Update Location
If you used this so far:
```java
void newLocationReceived(Location location)
```
You have to update it to:
```java
void didUpdateLocation(Location location)
```
### Transportation Mode
To use the transportation mode, you have to add this:
```java
void transportationMode(TransportationMode transportationMode);
```
### Activation Failed
You have to remove this:
```java
void activationFailed(int errorCode);
```

## AndroidManifest Tags 
Update the following tags

### Meta Data
If you used this so far:
```xml
<meta-data android:name="mobi.parktag.sdk.api.key" android:value="YOUR_API_KEY" />
```
You have to update it to:
```xml
<meta-data android:name="io.predict.sdk.API_KEY" android:value="YOUR_API_KEY" />
```
### Service tags
If you used this so far:
```xml
<service android:name="mobi.parktag.sdk.detection.services.ParktagCellManager" android:exported="false" />
<service android:name="mobi.parktag.sdk.detection.services.ParktagService" android:exported="false" />
<service android:name="mobi.parktag.sdk.detection.services.ParktagLocationManager" android:exported="false" />
<service android:name="mobi.parktag.sdk.detection.services.ParktagComService" android:exported="false" />
```
You have to update it to:
```xml
<service android:name="io.predict.sdk.detection.services.PIOMainService" android:exported="false" />
<service android:name="io.predict.sdk.detection.services.PIOUtilService" android:exported="false" />
<service android:name="io.predict.sdk.detection.services.PIOLocationService" android:exported="false" />
<service android:name="io.predict.sdk.detection.services.PIOComService" android:exported="false" />
```
### Receiver tags
If you used this so far:
```xml
<receiver android:name="mobi.parktag.sdk.detection.recievers.ParktagReceiver" >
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
You have to update it to:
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
_For a complete reference of the API, please check out our [API documentation and usage guide](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide)._
