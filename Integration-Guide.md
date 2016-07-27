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
