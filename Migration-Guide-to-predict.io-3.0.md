predict.io 3.0 is the major release of the previously known ParkTAG SDK, a delightful parking solution for Android, that now is made available for a wide range of new uses cases. As a major release, following Semantic Versioning conventions, 3.0 introduces several changes with its new architecture.

This guide is provided in order to ease the transition of existing applications using Parktag 2.X to the latest SDK, as well as explain the new design and structure.

## Instantiate SDK
To initiate the SDK and setting up Listener. 
```java
Parktag parktag = Parktag.getInstance(getApplicationContext());
parktag.setAppOnCreate(this);
parktag.setListener(parktagInterfaceInstance);	
```
You should update it to:
```java
PredictIO predictIO = PredictIO.getInstance(getApplicationContext());
predictIO.setAppOnCreate(this);
predictIO.setListener(predictIOListenerInstance);
```

## Starting SDK
To start SDK.
```java
Parktag instance = Parktag.getInstance(context);
instance.start();
```
You should update it to:
```java
PredictIO instance = PredictIO.getInstance(context);  
instance.start(PIOActivationListenerInstance);
```

## Stop SDK
To stop SDK.
```java
Parktag.getInstance(context).stop();
```
You should update it to:
```java
PredictIO.getInstance(context).stop();  
```

## Implementing Listener
We've changed the Listener of our SDK.
```java
ParktagInterface
```
You should update it to:
```java
PredictIOListener
```

## Listener Methods 
We have changed the call back functions of SDK, instead of multiple parameters we are using PIOTripSegment object and we also detect the transportation mode which is provided in separate SDK call back function, for more details on PIOTripSegment [click here](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#piotripsegment). Below is the list of changed functions.

### Vacated Parking
```java
void vacatedParking(Location startLocation, long timeOfDetection, TransportMode transportMode)
```
You should update it to:
```java
void departed(PIOTripSegment tripSegment)
```

### Vacated Parking Canceled
```java
void vacatedParkingCanceled()
```
You should update it to:
```java
void departureCanceled()
```

### Vehicle Parked Suspected
```java
void vehicleParkedSuspected(Location parkedLocation, long startTime, long endTime, TransportMode transportMode)
```
You should update it to:
```java
void arrivalSuspected(PIOTripSegment tripSegment);
```

### Vehicle Parked
```java
void vehicleParked(Location parkedLocation, long startTime, long endTime, TransportMode transportMode)
```
You should update it to:
```java
void arrived(PIOTripSegment tripSegment)
```

### Searching Parking
```java
void lookingForParking(Location location)
```
You should update it to:
```java
void searchingInPerimeter(Location location)
```

###  Did Update Location
```java
void newLocationReceived(Location location)
```
You should update it to:
```java
void didUpdateLocation(Location location)
```
### Transportation Mode
You should add this:
```java
void transportationMode(TransportationMode transportationMode);
```
### Activation Failed
You should remove this:
```java
void activationFailed(int errorCode);
```

## AndroidManifest Tags 
Update following tags

### Meta Data
```xml
<meta-data android:name="mobi.parktag.sdk.api.key" android:value="YOUR_API_KEY" />
```
You should update it to:
```xml
<meta-data android:name="io.predict.sdk.API_KEY" android:value="YOUR_API_KEY" />
```
### Service tags
```xml
<service android:name="mobi.parktag.sdk.detection.services.ParktagCellManager" android:exported="false" />
<service android:name="mobi.parktag.sdk.detection.services.ParktagService" android:exported="false" />
<service android:name="mobi.parktag.sdk.detection.services.ParktagLocationManager" android:exported="false" />
<service android:name="mobi.parktag.sdk.detection.services.ParktagComService" android:exported="false" />
```
You should update it to:
```xml
<service android:name="io.predict.sdk.detection.services.PIOMainService" android:exported="false" />
<service android:name="io.predict.sdk.detection.services.PIOUtilService" android:exported="false" />
<service android:name="io.predict.sdk.detection.services.PIOLocationService" android:exported="false" />
<service android:name="io.predict.sdk.detection.services.PIOComService" android:exported="false" />
```
### Receiver tags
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
You should update it to:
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
