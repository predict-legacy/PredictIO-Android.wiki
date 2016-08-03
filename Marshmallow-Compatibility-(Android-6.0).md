#### Marshmallow's Compatibility:

- As Marshmallow (API 23) has been rolled out, it is recommended to set your app target level to 23 or above and prompt users to grant permissions at runtime.
- For apps having target api level 23 or above.  
  - PredictIO tracker needs Locations access to get started. It is developer's responsibility to prompt the user to grant "Location" permission before starting the Tracker.
  - Since users can revoke "Location" permission at any time from the app Settings screen, note that this will also disable Tracker as well.
  - Please note, if user re-grants the same permission again from the app Settings, this will not automatically enable the Tracker.
  - **Note:** PredictIO Sdk is using 'Appache HTTP Client' and as marshmallow removes support for it, if you are having trouble with it, you need to add it's library declaration (with relevant proguarding rules) in your apps's gradle file. Ref: [Apache HTTP Client Removal](https://developer.android.com/about/versions/marshmallow/android-6.0-changes.html?hl=es#behavior-apache-http-client)
```gradle
android {
   	useLibrary  'org.apache.http.legacy'
}
```
- For apps having target api level less than 23.  
  - Tracker will run normally for all devices having OS less than 23.
  - For marshmallow and above devices, all permissions will be granted by default and tracker will run normally too.
  - But if a marshmallow or above user revokes "Location" permission from app settings, tracker will not work properly because app will not be able to get user's location.
- See [Permissions](https://developer.android.com/training/permissions/index.html?hl=es) documentation for more details.  
