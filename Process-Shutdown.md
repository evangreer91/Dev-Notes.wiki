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
   * override onSaveInstanceState and save the data in the state bundle
   
      ```
      const val KEY_REVENUE = "key_revenue"
      const val KEY_DESERTS_SOLD = "deserts_sold"
      const val KEY_TIMER_SECONDS = "timer_seconds"

      override fun onSaveInstanceState(outState: Bundle) {
         super.onSaveInstanceState(outState)
         //store value in bundle
         outState.putInt(KEY_REVENUE, revenue)
         outState.putInt(KEY_DESERTS_SOLD, dessertsSold)
         outState.putInt(KEY_TIMER_SECONDS, dessertTimer.secondsCount)
      }
      ```
   *  retrieve and use the data in onCreate if you are restarting the activity

      ```
      if(savedInstanceState != null) {
         revenue = savedInstanceState.getInt(KEY_REVENUE)
         dessertsSold = savedInstanceState.getInt(KEY_DESERTS_SOLD)
         dessertTimer.secondsCount = savedInstanceState.getInt(KEY_TIMER_SECONDS)
         showCurrentDessert()
      }
      ```

   * onRestoreInstanceState is called after onStart, it is usefil if you need to restore something after onStart is called
   * we want to keep the bundle small. generally far less than 100 kb.
* **configuration change** - a major change a device undergoes that causes the activity to be rebuilt