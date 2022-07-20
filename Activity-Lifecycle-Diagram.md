* **activity lifecycle** is made of the different states that the activity goes through from when its first initialized to when its destroyed

* Activity Lifecycle States:
   * initialized
   * created
   * started
   * resumed
   * destroyed

* keeping your activities and fragments from using excessive amounts of the operating system's limited resources requires knowing your activities current state
 
* Activity LifeCycle Callbacks:
   * onCreate
   * onStart
   * onResume
   * onDestroy
   * onPause
   * onStop
   * onRestart

* methods are called when the activity moves from one state to another
* you can perform an action during the lifecycle by overriding one of these callbacks 