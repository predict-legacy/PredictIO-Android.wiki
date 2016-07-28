predict.io 3.0 is the major release of the previously known ParkTAG SDK, a delightful parking solution for Android, that now is made available for a wide range of new uses cases. As a major release, following Semantic Versioning conventions, 3.0 introduces several changes with its new architecture.

This guide is provided in order to ease the transition of existing applications using Parktag 2.X to the latest SDK, as well as explain the new design and structure.

## Update SDK  
- Remove parktag SDK JAR from your app's libs folder
- Add the following to your project level build.gradle for latest SDK:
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

## Instantiate SDK
To initiate the SDK and setting up interface. 
```java
    Parktag parktag = Parktag.getInstance(getApplicationContext());
    parktag.setAppOnCreate(this);
    parktag.setListener(parktagListenerInstance);	
```
You should update it to:
```Objective-C
   PredictIO predictIO = PredictIO.getInstance(getApplicationContext());
   predictIO.setAppOnCreate(this);
   predictIO.setListener(predictIOInterfaceInstance);
```

## Starting SDK
To start SDK.
```java
Parktag instance = Parktag.getInstance(context);
// To enable in full precision mode  
instance.enableFullPrecision(true);
instance.start();
```
You should update it to:
```java
PredictIO instance = PredictIO.getInstance(context);  
// To enable in full precision mode  
instance.enableFullPrecision(true);  
instance.start();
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

## Implementing Interface
We've changed the Interface of our SDK.
```java
   ParktagInterface
```
You should update it to:
```java
   PredictIOInterface
```

## Interface Methods 
We also changed the callbacks of SDK. Below is the list of changed function.

### Vacated Parking
```java
void vacatedParking(Location startLocation, long timeOfDetection, TransportMode transportMode)
```
You should update it to:
```java
void departedLocation(Location departureLocation, long departureTime, TransportMode transportMode) 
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
void arrivalSuspectedFromLocation(Location arrivalLocation, long departureTime, long arrivalTime, TransportMode transportMode)
```

### Vehicle Parked
```java
void vehicleParked(Location parkedLocation, long startTime, long endTime, TransportMode transportMode)
```
You should update it to:
```java
 void arrivedAtLocation(Location arrivalLocation, long departureTime, long arrivalTime, TransportMode transportMode)
```

### Searching Parking
```java
void lookingForParking(Location location)
```
You should update it to:
```java
void searchingInPerimeter(Location location)
```

###  New Location
```java
void newLocationReceived(Location location)
```
You should update it to:
```java
void didUpdateLocation(Location location)
```
