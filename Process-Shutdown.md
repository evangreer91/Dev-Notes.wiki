* issue: users were saying they'd navigate away from the app, come back, and their score would be gone

* one of the OS's main concerns is keeping the foreground activity running smoothly
   * OS will regulate apps running in the background including limiting the amount of processing app at the background can do
   * app's process is shutdown silently in the background
   * when you navigate back, the app will be restarted

* Restoring the exact status of the activity usually requires some additional work

* ADB - android debug bridge - allows you to send instructions to emulators and devices
   * adb needs to be added to your path

      ```
      export PATH=<Path to platform-tools>:$PATH
      ```

   * you can use adb to stop app's process as if it was being destroyed by the OS
   * run the following command

      ```
      adb shell am kill <package name>
      ```
* when system shuts down app, it does effectively save data for you
   * android tries its best to reset app to state that it had before
   * Android OS takes the state of some of your views and saves them to a bundle whenever you navigate away from the activity
   * data that is saved is text in your edit text or back stack of your activity
   * we need to manually add data to the bundle yourself 

* onSaveInstanceState is a callback where you can save data you might need in case app is destroyed
   * it is called after activity is stopped 