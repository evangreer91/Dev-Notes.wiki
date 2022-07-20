* We want to actually see when lifecycle methods are called and in what order they are called

* use Android's logging API to output short messages to a console so I can view them and see what order they are triggered

* log statement has a info level, tag, and message
* tag is where you are creating log messages from

   ```
   Log.i("MainActivity", "onCreate called")
   ```
* Popular logging library called Timber:
   * benefits:
      * generates tags
      * avoids showing logs in released app APKs
      * easy integration with crash reporting
   * setup:
      * add timber to build.gradle

         ```
         implementation 'com.jakewharton.timber:timber:4.7.1'
         ```

      * make application class
         * base class that contains global application state for your entire app
         * main object that operating system uses to interact with your app

         ```
         class PusherApplication : Application() {

            override fun onCreate() {
               super.onCreate()
            }
         }
         ```

      * add application to manifest

         ```
         android:name=".PusherApplication"
         ```
      * initialize timber in application class

         ```
         Timber.plant(Timber.DebugTree())         
         ```

