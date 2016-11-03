This guide helps you upgrade your app across versions. It lists updates and the steps you should take to prepare your app for a migration. Please [click here](https://github.com/predict-io/PredictIO-Android/releases) to view the latest release notes.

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
