#### Marshmallow's Compatibility:

- As Marshmallow (API 23) has been rolled out, it is recommended to set your app target level to 23 or above and prompt users to grant permissions at runtime.
  - predict.io needs Locations access to get started. It is developer's responsibility to prompt the user to grant "Location" permission before starting the predict.io.
  - Since users can revoke "Location" permission any time from Settings, this will also disable predict.io as well.
  - If user revokes "Location" permission from settings, predict.io will not work properly because app will not be able to get user's location.
  - If user re-grants the same permission again from Settings, this will not automatically enable the predict.io. See [Permissions](https://developer.android.com/training/permissions/index.html?hl=es) documentation for more details.  

  - predict.io is using 'Apache HTTP Client' and as Marshmallow removes support for it, if you are having trouble with it, you need to add it's library declaration (with relevant proguarding rules) in your apps's gradle file. Ref: [Apache HTTP Client Removal](https://developer.android.com/about/versions/marshmallow/android-6.0-changes.html?hl=es#behavior-apache-http-client)
```gradle
android {
   	useLibrary  'org.apache.http.legacy'
}
```
- For apps having target API level less than 23, Lollipop or below.  
  - predict.io will run normally for all devices having OS API lower than 23.
  - For Lollipop or below devices, all permissions will be granted by default and predict.io will run normally too.
