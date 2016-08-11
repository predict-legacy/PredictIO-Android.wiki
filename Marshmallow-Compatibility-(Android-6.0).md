It is recommended to set your Android project's targetSdkVersion to 23 or above and prompt users to grant permissions at runtime.  

###If project having targetSdkVersion to 23 or above:
  - predict.io needs Locations access to get started. It is developer's responsibility to prompt the user to grant "Location" permission before starting the predict.io.
  - Since users can revoke *Location* permission any time from *System AppInfo Screen*, this will also disable predict.io as well.
  - If user re-grants the same permission again from *System AppInfo Screen*, this will not automatically enable the predict.io. See [Permissions](https://developer.android.com/training/permissions/index.html?hl=es) documentation for more details.  

  - predict.io is using 'Apache HTTP Client' and as Marshmallow removes support for it, if you are having trouble with it, you need to add it's library declaration (with relevant proguarding rules) in your apps's gradle file. Ref: [Apache HTTP Client Removal](https://developer.android.com/about/versions/marshmallow/android-6.0-changes.html?hl=es#behavior-apache-http-client)
```gradle
android {
   	useLibrary  'org.apache.http.legacy'
}
```
###If project having targetSdkVersion less than 23, Lollipop or below: 
  - predict.io will run normally for all devices having OS API lower than 23.
  - For Lollipop or below devices, all permissions will be granted by default and predict.io will run normally too.
  - But if a Marshmallow or above user revokes *Location* permission from *System AppInfo Screen*, predict.io will not work properly because app will not be able to get user's location.
