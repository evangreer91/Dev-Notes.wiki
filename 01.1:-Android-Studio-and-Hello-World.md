* **Activity**
   * single, focused thing that a user can do
   * typically has a layout associated with it that defines how UI elements appear on a screen
   * **activity_main.xml** - graphical rendition of the layout
   * **MainActivity.java** - code editor
* Gradle Scripts
   * Gradle build system makes it easy to include external binaries or other library modules to your build as dependencies
   * **settings.gradle (Project Settings)**
      * project-level repository settings and modules to include when building your app
      * dependencyResolutionManagement block configures the repositories and dependencies used by all modules in your project
      * when your dependency is something other than a local library or file tree, Gradle looks for the files in whichever online repositories are specified in this file
      

      ```
      dependencyResolutionManagement {
         repositories {
            google()
            mavenCentral()
         }
      }
      ```
   * **build.gradle (Project: Hello_World)**
      * project-level file for changing app-level configurations
      * each module has a build.gradle file of its own which allows you to configure build settings for each specific module
 * App and res folders
   * all code and resources for the app are located within app and res folders
   * **java folder**
      * com.example.helloworld - contains all files for the app package
      * com.example.helloworld (androidTest) and com.example.helloworld (test) - used for testing purposes
   * **res folder**
      * holds resources such as layouts, strings and images
      * activity typically has an associated layout as an XML file
   * **manifest folder**
      * contains files that provide essential information about your app to the Android system
      * AndroidManifest.xml describes all of the components of your Android app
* Using a virtual device
   * you can create a virtual device using the device manager
   * define the hardware characteristics of a device
   * with virtual devices, you can test apps on different device configurations with different API levels
   * when testing on a virtual device, it is good practice to start it up once at the beginning of your session
* Change app Gradle configuration
   * when you make changes to the build configuration files, Android Studio requires you to sync the project files
   * it imports build configuration changes and runs some checks to make sure configuration won't create build errors
* **Log statements**
   * Log statements can be displayed in the Logcat pane
   * Logcat can be set to verbose, debug, error, info and warn
   * The following is a log statement:
  
      ```
      Log.d("MainActivity", "Hello World");
      ```
   * Log - class for sending log messages
   * d - sets log to debug setting
   * "MainActivity" - tag used to filter messages, commonly the name of the activity
   * "Hello World" - actual log message
