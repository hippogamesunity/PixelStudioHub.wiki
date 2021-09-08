* Android 11 (API level 30) further enhances the platform, giving better protection to app and user data on external storage.
* Starting in Android 11, apps that use the scoped storage model can access only their own app-specific cache files.
* Starting in Android 11, apps cannot create their own app-specific directory on external storage.

Refer to [Storage updates in Android 11](https://developer.android.com/about/versions/11/privacy/storage) for more info.

**Pixel Studio** for Android uses `DCIM/Pixel Studio` as a working folder, which is now considered as an app-specific directory on external storage and is not allowed anymore. Thus, we have to migrate to the directory that the system provides for the app. Starting from version 3.51, Pixel Studio will ask you to confirm app folder migration from `DCIM/Pixel Studio` to the app specific directory. You can see the full path when opening the app storage from the main menu.