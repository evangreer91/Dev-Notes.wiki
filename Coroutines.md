* callbacks
   * you can start long running tasks on a background thread
   * informs you of the result on the main thread
   * code that heavily uses callbacks can be hard to read and harder to reason about
   * callbacks don't allow the use of some language features such as exceptions

* coroutines
   * allow us to convert callbacks to sequential code
   * can signal errors with exceptions
   * characteristics:
      * asynchronous
      * non-blocking
      * use suspend functions to make asynchronous code sequential
   * keyword suspend 
      * marks a function available to coroutines
      * suspends execution until the result is ready
      * does not specify the thread the code runs on
   * coroutine components:
      * job
         * cancellable thing with a lifecycle that culminates in completion
         * can be arranged into parent-child hierarchies 
      * dispatcher
         * sends off coroutines to run on various threads
      * scope
         * combines information to define the context in which the coroutine runs
         * keeps track of coroutines

* implementation:
   * In the view model
      * create a live data to hold the night
      
         ```
         private var tonight = MutableLiveData<SleepNight?>()
         ```
      * get all nights from the database
    
         ```
         private val nights = database.getAllNights()
         ```
      * set tonight in an init block

         ```
         init {
            initializeTonight()
         }
         ```
      * we need to specify a scope and launch the coroutine in that scope

         ```
         private fun initializeTonight() {
            uiScope.launch {
               tonight.value = getTonightFromDatabase()
            }
         }
         ```

      * we specify a suspend function. Create another coroutine from the io context
      * if the start time and end time are not the same, we know that it is not tonight and we return null

         ```
         private suspend fun getTonightFromDatabase(): SleepNight? {
            return withContext(Dispatchers.IO) {
               var night = database.getTonight()
               if(night?.endTimeMilli != night?.startTimeMilli) {
                  night = null
               }
               night 
            }
         }
         ```
      * we set up the start time handling
      * we create a new night that captures the current time as start time
      * insert it into the database
      * set tonight to the new night 

         ```
         fun onStartTracking() {
            uiScope.launch {
               val newNight = SleepNight()
               insert(newNight)
               tonight.value = getTonightFromDatabase()
            }
         }

         suspend fun insert(night: SleepNight) {
            withContext(Dispatch.IO) {
               database.insert(tonight)
            }
         }
         ```  
     * General pattern:
        * launch a coroutine on the UI thread since result affects the UI
        * call a suspend function that does the long running work
        * define the suspend function to run the long running work on a separate thread

        ```
        fun someWorkNeedsToBeDone {
           uiScope.launch {
              suspendFunction()
           }
        }

        suspend fun suspendFunction() {
           withContext(Dispatchers.IO) {
              longrunningwork()
           }
        }   
        ```

* in the xml layout, we can add click handlers to call the tracking functions

   ```
   android:onClick="@{() -> sleepTrackerViewModel.onStartTracking()}"
   android:onClick="@{() -> sleepTrackerViewModel.onStopTracking()}"
   android:onClick="@{() -> sleepTrackerViewModel.onClear()}"
   ``` 