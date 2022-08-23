* Android apps must request permissions to access sensitive user data
* Each app publicizes the permissions it requires by including users permission tags in the Android manifest file
* the internet permission is considered a **normal permission**
* android libraries can have their own Android manifest file which can be used to publish permissions that the library requires
* If app targets API level 23 or higher, the app will both need to declare these permissions in the manifest and ask the user to grant the permission at runtime
* highly sensitive special permissions can only be given within system settings