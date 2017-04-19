### Setting up the SDK
#### Overview
* [Instantiate predict.io](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#instantiate-predictio) - Instantiate predict.io and setup the callbacks.
* [Start predict.io](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#start-predictio) - Start getting callbacks from predict.io.
* [Stop predict.io](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#stop-predictio) - Stop getting callbacks from predict.io.
* [Get predict.io status](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#predictio-status) - Check status of predict.io, whether it is active or not.
* [Get the device identifier](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#device-identifier) - An alphanumeric string that uniquely identifies a device to predict.io.

#### Details
##### Instantiate predict.io
Here we instantiate predict.io, set the callbacks.
```java
// Implement PredictIOListener in your class which extends Application class and instantiate predict.io object.
public class YOUR_APPLICATION_CLASS extends Application implements PredictIOListener {

 @Override
 public void onCreate() {
 ...
 // The following code sample instantiate predict.io SDK and sets the callbacks:
 PredictIO predictIO = PredictIO.getInstance(getApplicationContext());
 predictIO.setAppOnCreate(this);
 predictIO.setListener(this);                   
 ...
 }
```
##### Start predict.io
This starts predict.io if the API-Key is set, otherwise it returns an Error.

```java
/**
 * This method starts predict.io tracker, it will validate the API KEY (Asynchronously),
 * if predict.io activated successfully 'onActivated' method of PIOActivationListener will be
 * invoked otherwise 'onActivationFailed' method will be invoked with appropriate error code.
 *
 * @throws Exception with message "Google Play Services Error" if Google Play services are not installed
 *                   with message "Permission is not granted by user." if required dangerous permission is not granted.
 */
 @RequiresPermission(allOf = {Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.ACCESS_COARSE_LOCATION})
 void start(PIOActivationListener activationListener);
```
###### Sample code
```java
 PredictIO.getInstance(context).start(PIOActivationListenerInstance);
```
##### Stop predict.io
Stops predict.io tracker and reset tracker state
```java
/**
 * Stops predict.io tracker and reset tracker state
 */
 void stop();
```
###### Sample code
```java
 PredictIO.getInstance(context).stop();
```
##### predict.io Status
This method returns the status of predict.io, predictIOStatus (i.e. if it is active or not).
```java
/**
 * This method returns predict.io's status, PredictIOStatus (i.e. if it is active or not).
 *
 * @return PredictIOStatus which represents the current predict.io state.
 * ACTIVE: predict.io is in a working/running state.
 * LOCATION_DISABLED: predict.io is not in a working state, GPS is disabled from location settings.
 * AIRPLANE_MODE_ENABLED: predict.io is not in a working state, Airplane mode is enabled in settings.
 * INSUFFICIENT_PERMISSION: predict.io has not been authorized by user to use location services at any time.
 * IN_ACTIVE: predict.io has not been started. It is in inactive state.
 */
 PredictIOStatus getStatus();
```
###### Sample code
```java
 PredictIO.getInstance(context).getStatus();  
```
##### Device Identifier
An alphanumeric string that uniquely identifies a device to predict.io.
```java
/**
 * Use this method to get unique id(Identifier) assigned to each device by predict.io
 *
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
* [predict.io Listener Callbacks](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#predictio-listener-callbacks)  - Set predict.io's callbacks
* [predict.io Notify](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#predictio-notify)  - Notifies predict.io that app has initialized.
* [predict.io Search](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#predictio-search)  - Enable/disable searching in perimeter for parking.
* [predict.io Custom Parameters](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#predictio-custom-parameters)  -
Set custom parameters in predict.io
* [predict.io Webhook URL](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#predictio-webhook-url)  -
Set webhook URL in predict.io to receive detected events
* [predict.io Home & Work Zones](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#predictio-home-&-work-zones)  - Get home and work zones detected by predict.io

#### Details
##### predict.io Listener Callbacks
Instance of implemented PredictIOListener must be set to receive predict.io events
```java
/**
 * Instance of implemented PredictIOListener must be set to receive predict.io events
 *
 * @param listener Object which implements PredictIOListener
 */
 void setListener(PredictIOListener predictIOListener)
```
###### Sample code
```java
 PredictIO.getInstance(context).setListener(PredictIOListenerInstance);
```

##### predict.io Notify
Call this method within onCreate() of Application class. This notifies predict.io that app has initialized.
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

##### predict.io Search
Use this method to enable/disable searching in perimeter.
```java
/**
 * Enable/disable searching for parking
 *
 * @param enabled
 */
 void enableSearchingInPerimeter(boolean enabled)
```
###### Sample code
```java
 PredictIO.getInstance(context).enableSearchingInPerimeter(true);
```

Use this method to verify if predict.io searching in perimeter is enabled or not.
```java
/**
 * Use this method to verify if predict.io searching in perimeter is enabled or not
 *
 * @return true if search is enabled otherwise false
 */
 public boolean isSearchingInPerimeterEnabled()
```
###### Sample code
```java
boolean isSearchingEnabled = PredictIO.getInstance(context).isSearchingInPerimeterEnabled();
```
##### predict.io Custom Parameters
Use this method to set custom parameters (String key/value) in predict.io server calls
```java
/**
 * Set custom parameters which can then be sent to a user defined webhook url
 *
 * @param key   string key
 * @param value string value
 */
 void setCustomParameter(String key, String value)
```
###### Sample code
```java
 PredictIO.getInstance(context).setCustomParameter("device_token","APA91bEzXWz5oGeWNzsE2MNddaR9q");
```

##### predict.io Webhook URL  
Use this method to set a webhook url where all the detected events can then be forwarded along with the custom parameters. This webhook will not support additional authentication. So any additional validation of legitimate requests must take place.

```java
/**
 * Set a webhook url where all the detected events can then be forwarded along with the custom parameters.
 * This webhook will not support additional authentication. So any additional validation of legitimate requests must take place beforehand.
 *
 * @param url to receive detected events
 */
 void setWebhookURL(String url)
```
###### Sample code  
```java
 PredictIO.getInstance(context).setWebhookURL("http://events.your-awesome-app.com/");
 ```
##### predict.io Home & Work Zones  
Following are the home and work zone methods.

##### getHomeZone  
Use this method to detect a user’s home zone with predict.io.
```java
/**
 * This method returns home zone detected by predict.io
 *
 * @return PIOZone, user’s home zone detected by predict.io (or null if not detected yet)
 */
 PIOZone getHomeZone()
 ```
###### Sample code    
```java
 PredictIO.getInstance(context).getHomeZone();
```
##### getWorkZone  
Use this method to get work zone detected by predict.io  
```java
/**
 * This method returns work zone detected by predict.io
 *
 * @return PIOZone, user’s work zone detected by predict.io (or null if not detected yet
 */
 PIOZone getWorkZone()
 ```
###### Sample code    
```java
 PredictIO.getInstance(context).getWorkZone();
```
##### clearZoneHistory  
Use this method to clear work and home zones data  
```java
/**
 * Clear historic zone data used to predict different zones like home or work zones
 */
 void clearZoneHistory()
 ```
###### Sample code    
```java
 PredictIO.getInstance(context).clearZoneHistory();
```

#### Removed Methods
The following deprecated methods have been removed.

##### restart
```java
/**
 * This method restarts tracker after a reboot of device
 * This method has been deprecated since 2.1
 */
 void restart()
```
##### isEnabled
```java
/**
 * This method determines whether tracker is enabled or not
 * This does not mean that tracker is actually running but it is not in active state
 * due to GPS is off or some other missing requirement.
 * This method has been deprecated since 2.1, to check running state refer to isTrackerRunning();
 *
 * @return true: if predict.io is enabled else false
 */
 boolean isEnabled()
```
##### setPrecision
```java
/**
 * High/Low precision mode, High precision mode gives much better results but uses little bit more battery.
 * It can be set any time, but will also reset predict.io state.
 *
 * @param PrecisionMode
 */
 void setPrecision(PrecisionMode precisionMode)
```
##### getPrecision
```java
/**
 * Use this method to verify if predict.io is active in high precision mode or low precision mode
 *
 * @return predict.io active precision mode
 */
 PrecisionMode getPrecision()
```

### PIOTripSegment
PIOTripSegment represents a trip segment that contains UUID, departure location, departure time, arrival location, arrival time and transportation mode for this segment.

```java
public class PIOTripSegment {
    // UUID
    public final String UUID;
    // Event UUID
    public final String event_UUID;
    // Location from where the user departed
    public final Location departureLocation;
    // Start time of the trip
    public final Date departureTime;
    // Location where the user arrived and ended the trip
    public final Location arrivalLocation;
    // Stop time of the trip
    public final Date arrivalTime;
    // Mode of transport
    public final TransportationMode transportationMode;
    // Departure zone
    public final PIOZone departureZone;
    // Arrival zone
    public final PIOZone arrivalZone;
    // Stationary after arrival at destination
    public final Boolean stationaryAfterArrival;
}
```

### Transportation Mode
Transportation mode represents mode of transportation that is predicted by predict.io during the trip.
Transport mode detection requires internet/data-connection.
```java
public enum TransportationMode {
    // current transport mode is Undetermined
    UNDETERMINED(0),
    // current transport mode is Car
    CAR(1),
    // current transport mode is other than Car
    NON_CAR(2),
    // current transport mode is Bicycle
    BICYCLE(3);
}
```
### Home & Work Zones
predict.io predicts user's home and work zones after some days/trips of tracker activation.

```java
public class PIOZone {
    public enum PIOZoneType {
        HOME,
        WORK,
        OTHER
    }
    public final PIOZoneType zoneType;
    public final LatLng center;
    public final long radius;
    ...
}
```
PIOZone is a data object that contains information about particular zone.
* **`Center:`** The center point (latitude, longitude) of zone.
* **`Radius:`** The radius of a  zone which at the moment is always 150m.
* **`ZoneType:`** Zone type could be HOME, WORK or OTHER.

#### Information in PIOTripSegment:
Departed and arrived event zone information is present in PIOTripSegment object returned in particular event callback. A user is considered to be in a particular zone if event location lies within the radius of that zone.

### SDK Callbacks
#### Overview
* [Departed](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#departed) - Invoked when the user has just departed.
* [CanceledDeparture](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#canceled-departure) - Invoked when the last departure event is unable to validate.
* [DetectedTransportationMode](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#detected-transportation-mode) -  Invoked when predict.io detects transportation mode
* [SuspectedArrival](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#suspected-arrival) - Invoked when predict.io suspects that the user has just arrived.
* [Arrived](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#arrived) -  Invoked when the user has just arrived at the destination.
* [SearchingInPerimeter](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#searching-in-perimeter) - Invoked when the user is searching for a parking space at a specific location.
* [DidUpdateLocation](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#did-update-location) - Invoked when new location information is received from location services.
* [BeingStationaryAfterArrival](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#being-stationary-after-arrival) - Invoked after few minutes of arriving at the destination and detects if the user is stationary or not
* [TraveledByAirplane](https://github.com/predict-io/PredictIO-Android/wiki/API-Documentation-&-Usage-Guide#traveled-by-airplane-alpha) - Invoked when predict.io detects that the user has traveled by airplane.

#### Event callbacks flow diagram
![](Images/PredictIOEventsFlow.png)

#### Details
##### Departed
This method is invoked when predict.io detects that the user has just departed
```java
/**
 * This method is invoked when predict.io detects that the user has just departed from his location
 * and have started a new trip
 *
 * @param tripSegment PIOTripSegment contains details about departed event. The following properties
 *                    are populated currently
 *                    UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *                    event_UUID: Unique ID for particular event, e.g. departed event Id
 *                    departureLocation: The Location from where the user departed
 *                    departureTime: Time of departure
 *                    departureZone: Departure zone
 */
void departed(PIOTripSegment tripSegment);
```
##### Canceled Departure
This method is invoked when predict.io is unable to validate the last departure event.
```java
/**
 * This method is invoked when predict.io is unable to validate the last departure event. This
 * can be due to invalid data received from sensors or the trip amplitude. i.e. If the trip takes
 * less than 5 minutes or the distance travelled is less than 1km
 *
 * @param tripSegment: PIOTripSegment have departure canceled event information. The following properties
 *                     are populated currently
 *                     UUID: Unique ID for a trip segment, e.g. to link departure and departure canceled events
 *                    `event_UUID: Unique ID for particular event, e.g. departure cancellation event Id
 *                     departureLocation: The Location from where the user departed
 *                     departureTime: Time of departure
 *                     transportationMode: Mode of transportation
 */
void canceledDeparture(PIOTripSegment tripSegment);
```
##### Detected Transportation mode
This method is invoked when predict.io detects a transportation mode.
Transport mode detection requires internet/data-connection.
```java
/**
 * This method is invoked when predict.io detects transportation mode
 *
 * @param tripSegment: PIOTripSegment contains details about users transportation mode. The
 *                     following properties are populated currently
 *                     UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *                     event_UUID: Unique ID for particular event, e.g. detected transport mode event Id
 *                     departureLocation: The Location from where the user departed
 *                     departureTime: Time of departure
 *                     transportationMode: Mode of transportation
 *                     departureZone: Departure zone
 */
void detectedTransportationMode(PIOTripSegment tripSegment);
```
##### Suspected Arrival
This method is invoked when predict.io suspects that the user has just arrived
```java
/**
 * This method is invoked when predict.io suspects that the user has just arrived at his location
 * and have ended a trip. Most of the time it is followed by a confirmed arrived event. If you
 * need only confirmed arrival events, use {@link #arrived(PIOTripSegment tripSegment)} method instead
 *
 * @param tripSegment: PIOTripSegment contains details about arrival suspected event. The following
 *                     properties are populated currently
 *                     UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *                     event_UUID: Unique ID for particular event, e.g. suspected arrival event Id
 *                     departureLocation: The Location from where the user departed
 *                     arrivalLocation: The Location where the user arrived and ended the trip
 *                     departureTime: Time of departure
 *                     arrivalTime: Time of arrival
 *                     transportationMode: Mode of transportation
 *                     departureZone: Departure zone
 *                     arrivalZone: Arrival Zone
 */
 void suspectedArrival(PIOTripSegment tripSegment);
```
##### Arrived
This method is invoked when predict.io detects that the user has just arrived at destination.
```java
/**
 * This method is invoked when predict.io detects that the user has just arrived at destination
 *
 * @param tripSegment: PIOTripSegment contains details about arrived event. The following properties
 *                     are populated currently
 *                     UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *                     event_UUID: Unique ID for particular event, e.g. arrived event Id
 *                     departureLocation: The Location from where the user departed
 *                     arrivalLocation: The Location where the user arrived and ended the trip
 *                     departureTime: Time of departure
 *                     arrivalTime: Time of arrival
 *                     transportationMode: Mode of transportation
 *                     departureZone: Departure zone
 *                     arrivalZone: Arrival Zone
 */
 void arrived(PIOTripSegment tripSegment);
```
##### Searching in perimeter
This method is invoked when predict.io detects that the user is searching for a parking space at a specific location in his/her car.
```java
/**
 * This method is invoked when predict.io detects that the user is searching for a
 * parking space at a specific location
 *
 * @param location: The Location where predict.io identifies that user is searching for a parking space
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
 *
 * @param location: New location
 */
 void didUpdateLocation(Location location);
```
##### Being Stationary After Arrival
This method is invoked after few minutes of arriving at the destination and detects if the user
is stationary or not
```java
/**
 *  This method is invoked after few minutes of arriving at the destination and detects if the user
 *  is stationary or not
 *
 * @param tripSegment: PIOTripSegment contains details about arrived event. The following properties
 *                     are populated currently
 *                     UUID: Unique ID for a trip segment, e.g. to link departure and arrival events
 *                     event_UUID: Unique ID for particular event, e.g. departure cancellation event Id
 *                     departureLocation: The Location from where the user departed
 *                     arrivalLocation: The Location where the user arrived and ended the trip
 *                     departureTime: Time of departure
 *                     arrivalTime: Time of arrival
 *                     transportationMode: Mode of transportation
 *                     departureZone: Departure zone
 *                     arrivalZone: Arrival Zone
 *                     stationaryAfterArrival: User activity status as stationary or not
 */
void beingStationaryAfterArrival(PIOTripSegment tripSegment);
```
##### Traveled By Airplane (Alpha)
This method is invoked when predict.io detects that the user has traveled by airplane and
just arrived at destination, this event is independent of usual vehicle trip detection and
will not have predecessor departed event
```java
/**
 * This method is invoked when predict.io detects that the user has traveled by airplane and
 * just arrived at destination, this event is independent of usual vehicle trip detection and
 * will not have predecessor departed event
 *
 * @param tripSegment: PIOTripSegment contains details about traveled by airplane event. The
 *                     following properties are populated currently
 *                     UUID: Unique ID for a trip segment
 *                     event_UUID: Unique ID for particular event, e.g. travel by airplane event Id
 *                     departureLocation: The Location from where the user started journey
 *                     arrivalLocation: The Location where the user arrived and ended the journey
 *                     departureTime: Time of departure
 *                     arrivalTime: Time of arrival
 */
void traveledByAirplane(PIOTripSegment tripSegment);
```
> ***Note:*** 'traveledByAirplane()' is an alpha feature and disabled by default. Please contact us at developer@predict.io if you want to enable it.


## Local Broadcast
These local broadcast actions/events triggered by predict.io.

```java
public class PredictIO {
  public static final String DEPARTED_EVENT = "DEPARTED_EVENT";
  public static final String CANCELED_DEPARTURE_EVENT = "CANCELED_DEPARTURE_EVENT";
  public static final String SUSPECTED_ARRIVAL_EVENT = "SUSPECTED_ARRIVAL_EVENT";
  public static final String ARRIVED_EVENT = "ARRIVED_EVENT";
  public static final String SEARCHING_PARKING_EVENT = "SEARCHING_PARKING_EVENT";
  public static final String DETECTED_TRANSPORTATION_MODE_EVENT = "DETECTED_TRANSPORTATION_MODE_EVENT";
  public static final String BEING_STATIONARY_AFTER_ARRIVAL_EVENT = "BEING_STATIONARY_AFTER_ARRIVAL_EVENT";
  public static final String TRAVELED_BY_AIRPLANE_EVENT = "TRAVELED_BY_AIRPLANE_EVENT";
 ...
}
```

##### Sample codes
The param of particular PredictIOListener methods are sent by intent as a Parcelable (PIOTripSegment/Location) object and can be fetched from the intent.

###### For events with PIOTripSegment (departed, arrivalSuspected, arrived, transportationMode, beingStationaryAfterArrival, detectLargeDistanceTravel)
```java
String intentAction = intent.getAction();
PIOTripSegment pioTripSegment = intent.getParcelableExtra("PIOTripSegment");
```
###### For events with Location (searchingInPerimeter,  didUpdateLocation)
```java
String intentAction = intent.getAction();
Location location = intent.getParcelableExtra("Location");
```
