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
      * create a job
      
         ```
         private var viewModelJob = Job()
         ```
      * override onCleared to cancel all coroutines started by view model

         ```
         override fun onCleared() {
            super.onCleared()
            viewModelJob.cancel()
         }
         ```
      * define scope for coroutine to run in
      * determines what thread the coroutine will run in and also needs to be associated with a job
      * coroutines launched in UI scope will run on main thread

         ```
         private val uiScope = CoroutineScope(Dispatchers.Main + viewModelJob)
         ```     
       