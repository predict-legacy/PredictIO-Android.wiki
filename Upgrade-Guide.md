This guide helps you upgrade your app across versions. It lists updates and the steps you should take to prepare your app for a migration. Please [click here](https://github.com/predict-io/PredictIO-Android/releases) to view the latest release notes.

### Upgrading from v3.2.0 to v3.2.1
Add following permission in `AndroidManifest.xml` file.

###### Permission tag
```xml
<uses-permission android:name="android.permission.WAKE_LOCK" />
```

### Upgrading from v3.1.0 to v3.2.0
Three of the callbacks of listener has been renamed as given below, changed them accordingly in your code:

#### Listener Methods
##### Detected Transportation Mode
Rename
```java
void transportationMode(PIOTripSegment tripSegment)
```
to
```java
void detectedTransportationMode(PIOTripSegment tripSegment)
```
###### Local Broadcast:
Rename action from `TRANSPORTATION_MODE_EVENT` to `DETECTED_TRANSPORTATION_MODE_EVENT`
##### Suspected Arrival
Rename
```java
void arrivalSuspected(PIOTripSegment tripSegment)
```
to
```java
void suspectedArrival(PIOTripSegment tripSegment)
```
###### Local Broadcast:
Rename action from `ARRIVAL_SUSPECTED_EVENT` to `SUSPECTED_ARRIVAL_EVENT`
##### Canceled Departure
Rename
```java
void departureCanceled(PIOTripSegment tripSegment)
```
to
```java
void canceledDeparture(PIOTripSegment tripSegment)
```
###### Local Broadcast:
Rename action from `DEPARTURE_CANCELED_EVENT` to `CANCELED_DEPARTURE_EVENT`
### Upgrading from v3.0.1 to v3.1.0
Below you will find the changed function and how to update them.

#### Listener Methods
##### Vacated Parking Canceled
If you used this so far:
```java
void departureCanceled()
```
You have to update it to:
```java
void departureCanceled(PIOTripSegment tripSegment)
```

### Upgrading from v3.0.0 to v3.0.1
No changes required.
