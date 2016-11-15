This guide helps you upgrade your app across versions. It lists updates and the steps you should take to prepare your app for a migration. Please [click here](https://github.com/predict-io/PredictIO-Android/releases) to view the latest release notes.

### Upgrading from v3.1.0 to v3.2.0
Below you will find the changed function and how to update them.

#### Listener Methods
##### Detected Transportation Mode
If you used this so far:
```java
void transportationMode(PIOTripSegment tripSegment)
```
You have to update it to:
```java
void detectedTransportationMode(PIOTripSegment tripSegment)
```
##### Suspected Arrival
If you used this so far:
```java
void arrivalSuspected(PIOTripSegment tripSegment)
```
You have to update it to:
```java
void suspectedArrival(PIOTripSegment tripSegment)
```
##### Canceled Departure
If you used this so far:
```java
void departureCanceled(PIOTripSegment tripSegment)
```
You have to update it to:
```java
void canceledDeparture(PIOTripSegment tripSegment)
```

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
