### Setting up the SDK
#### Overview
* Instantiate predict.io - Instantiate predict.io and setup the callbacks.
* Start predict.io - Start getting callbacks from predict.io. 
* Stop predict.io - Stop getting callbacks from predict.io.
* Get predict.io status - Check status of predict.io, whether it is active or not.
* Get device identifier - An alphanumeric string that uniquely identifies a device to predict.io.

#### Details
##### Instantiate predict.io
Here we instantiate predict.io, set the callbacks.
```java
// Implement PredictIOInterface in your class which extends Application class and instantiate predict.io object.
public class YOUR_APPLICATION_CLASS extends Application implements PredictIOInterface {

 @Override
 public void onCreate() {
 super.onCreate();
 // The following code sample instantiate predict.io SDK and sets the callbacks:
 PredictIO predictIO = PredictIO.getInstance(getApplicationContext());
 predictIO.setAppOnCreate(this);
 predictIO.setListener(this);                   

 //Your app code..
 }
...
```
##### Start predict.io
This starts predict.io if the API-Key is set, otherwise it returns an error in activationFailed(errorCode).  
[Permissions](http://developer.android.com/intl/es/guide/topics/security/permissions.html#normal-dangerous)
```java
/**
 * Starts the predict.io Tracker.
 * This method will validate the API KEY (Asynchronously), incase of failure
 * activationFailed method (of PredictIOInterface) will be called with appropriate error code
 *
 * @throws Exception with message "Google Play Services Error" if Google Play services are not installed
 *                   with message "Permission is not granted by user." if required dangerous permission is not granted.
 */
    @RequiresPermission(allOf = {
            Manifest.permission.ACCESS_FINE_LOCATION,
            Manifest.permission.ACCESS_COARSE_LOCATION})
 void start();
```
###### Sample code
```java
 // To start tracker
 PredictIO.getInstance(context).start();
```
##### Stop predict.io
```java
/**
 * Stops predict.io tracker and reset tracker state
 */
 void stop();
```
###### Sample code
```java
 // To stop tracker
 PredictIO.getInstance(context).stop();
```
##### predict.io Status
This method returns the status of predict.io. predictIOStatus (i.e. if it is active or not).
```java
/**
 * Use this method to verify if Tracker is active or not
 *
 * @return true, if predict.io tracker is in running state otherwise false
 */

 boolean isTrackerRunning();
```
###### Sample code
```java
 // tracker status
 PredictIO.getInstance(context).isTrackerRunning();  
```
##### Device Identifier
An alphanumeric string that uniquely identifies a device to predict.io.
```java
/**
 * Use this method to get unique id(Identifier) assigned to each device by predict.io 
 *
 * @param Context
 * @return UUID
 */
 String getDeviceIdentifier();
```
###### Sample code
```java
 PredictIO.getInstance(context).getDeviceIdentifier();
```

### SDK Methods
#### Overview
* Full Precision - Special mode which gives better results.
* Precision Status - Shows whether full precision mode is active or not.
* Callbacks predict.io - Set predict.io's callbacks
* Required Permissions - An array of [permissions](http://developer.android.com/intl/es/guide/topics/security/permissions.html#normal-dangerous) required to start predict.io tracker.
* Notifies predict.io - Notifies predict.io that app has initialized.

#### Details
##### Full Precision 
This method set full precision mode, which gives much better results.
```java
/**
 * Enables/Disables full precision mode, Full precision mode gives much better results but uses little bit more battery.
 * It can enabled any time, but disabling will also reset tracker state.
 *
 * @param enabled
 */
 void enableFullPrecision(boolean)
```
###### Sample code
```java
 PredictIO.getInstance(context).enableFullPrecision(true);
```

##### Precision Status
This method to verify if Tracker is active in full precision mode.
```java
/**
 * Use this method to verify if Tracker is active in full precision mode or not
 *
 * @return true if predict.io is in full precision otherwise false
 */
 boolean isFullPrecisionEnabled()
```
###### Sample code
```java
 PredictIO.getInstance(context).isFullPrecisionEnabled();
```

##### Callbacks predict.io
This method set predict.io callbacks.
```java
/**
 * Instance of implemented PredictIOInterface must be set to receive  predict.io events
 *
 * @param listener Object which implements PredictIOInterface
 */
 void setListener(PredictIOInterface)
```
###### Sample code
```java
 PredictIO.getInstance(context).setListener(PredictIOInterfaceInstance);
```

##### Required Permissions
This method return an array of permissions required to start predict.io tracker.
```java
/**
 * Dangerous Permissions Ref: Permissions
 *
 * @return array of dangerous permissions required to start predict.io tracker
 */
 static String[] getAllRequiredDangerousPermissions()
```
###### Sample code
```java
 PredictIO.getAllRequiredDangerousPermissions();
```

##### Notifies predict.io
This notifies predict.io that app is initialized.
```java
/**
 * Call this method within onCreate() of Application class.
 * This notifies predict.io that app has initialized.
 */
 void setAppOnCreate(Application)
```
###### Sample code
```java
 PredictIO.getInstance(context).setAppOnCreate(ApplicationInstance);
```

### SDK Callbacks
#### Overview
* departedLocation - Invoked when the user has just departed.
* departureCanceled - Invoked when the last departure event is unable to validate.
* arrivalSuspectedFromLocation - Invoked when predict.io suspects that the user has just arrived.
* arrivedAtLocation -  Invoked when the user has just arrived at the destination.
* searchingInPerimeter - Invoked when the user is searching for a parking space at a specific location.
* didUpdateLocation - Invoked when new location information is received from location services.
* activationFailed -  Invoked when predict.io receives new location from its location provider

####Details
##### Departed location
This method is invoked when predict.io detects that the user has just departed
```java
/** 
 * This method is invoked when predict.io detects that the user has just departed 
 * from their location and started a new trip
 * @param departureLocation: Location from where the user departed
 * @param departureTime: Start time of the trip
 * @param transportMode: Mode of transport
 */
 void departedLocation(Location departureLocation, long departureTime, TransportMode transportMode);
```
##### Departure canceled
This method is invoked when predict.io is unable to validate the last departure event.
```java
/** 
 * This method is invoked when predict.io is unable to validate the last departure event. 
 * This can be due to invalid data received from sensors or the trip amplitude. 
 * i.e. If the trip takes less than 5 minutes or the distance travelled is less than 1km
 */
 void departureCanceled();
```
##### Arrival suspected from location
This method is invoked when predict.io suspects that the user has just arrived
```java
/** 
 * This method is invoked when predict.io suspects that the user has just arrived 
 * at their location and ended a trip
 * Most of the time it is followed by a confirmed arrivedAtLocation event
 * If you only need confirmed arrival events, use arrivedAtLocation method (below) instead
 * @param departureLocation: Location where the user departed
 * @param arrivalLocation: Location where the user arrived and ended the trip
 * @param departureTime: Start time of trip
 * @param arrivalTime: Stop time of trip
 * @param transportMode: Mode of transport
 */
 void arrivalSuspectedFromLocation(Location arrivalLocation, long departureTime, long arrivalTime, TransportMode transportMode);
```
##### Arrived at location
This method is invoked when predict.io detects that the user has just arrived at destination.
```java
/** 
 * This method is invoked when predict.io detects that the user has just arrived at destination
 * @param arrivalLocation: Location where the user arrived and ended a trip
 * @param departureLocation: Location from where the user departed
 * @param departureTime: Start time of trip
 * @param arrivalTime: Stop time of trip
 * @param transportMode: Mode of transport
 */
 void arrivedAtLocation(Location arrivalLocation, long departureTime, long arrivalTime, TransportMode transportMode);
```
##### Searching in perimeter
This method is invoked when predict.io detects that the user is searching for a parking space at a specific location.
```java
/** 
 * This method is invoked when predict.io detects that the user is searching for a 
 * parking space around a specific location
 * @param location: Location where predict.io identifies that user is searching for a parking space
 */
 void searchingInPerimeter(Location location);
```
##### Did update location
This method is invoked when new location information is received from location services
```java
/** 
 * This is invoked when new location information is received from location services
 * Implemented this method if you need raw GPS data, instead of creating new location manager
 * Since, it is not recommended to use multiple location managers in a single app
 * @param location: New location
 */
 void didUpdateLocation(Location location);
```
##### Activation Failed
This method is called when there is any failure in activation of predict.io  
[Error codes for GoogleApiClient](https://developers.google.com/android/reference/com/google/android/gms/common/ConnectionResult)

```java
/**
 * @param errorCode 
 *  -> Error codes for GoogleApiClient
 *  SERVICE_MISSING = 1;
 *  SERVICE_VERSION_UPDATE_REQUIRED = 2;
 *  SERVICE_DISABLED = 3;
 *  SIGN_IN_REQUIRED = 4;
 *  INVALID_ACCOUNT = 5;
 *  RESOLUTION_REQUIRED = 6;
 *  NETWORK_ERROR = 7;
 *  INTERNAL_ERROR = 8;
 *  SERVICE_INVALID = 9; DEVELOPER_ERROR = 10;
 *  LICENSE_CHECK_FAILED = 11;
 *  DATE_INVALID = 12;
 *  CANCELED = 13;
 *  TIMEOUT = 14;
 *  INTERRUPTED = 15;
 *  DRIVE_EXTERNAL_STORAGE_REQUIRED = 1500;
 *  -> Other Error Codes
 *  API_KEY_AUTHENTICATION_FAILED = 401;
 */
 void activationFailed(int errorCode);
```
