* end-to-end tests will boot up the entire activity with the real repository
* **Black box** tests - written without knowing about the implementation
* Espresso is great for this purpose
* the end-to-end test is flaky since it is working with the _real_ repository
   * it is working with the local data source and remote data source which are not always in sync
* We need to sometimes provide our own synchronization mechanism
   * Espresso idling resource
      * tracks whether application is busy or idle for espresso
      * if application is idle, espresso can continue testing
      * if application is working, espresso will wait until idle
      * CountingIdlingResource
          * makes sure that espresso waits during long running tasks involving the network and database
          * singleton class that tells espresso that tasks are still running
          * allows you to increment and decrement a counter
             * if counter is greater than zero, app is running
             * if counter is less than or equal to zero, app is idle
          * wrapEspressoIdlingResource is used to do this logic for you and remove unnecessary boilerplate
          * Note: it is strange that testing code is in our application code, but this is how espresso currently works 
      * DataBindingIdlingResource
          * makes espresso stay in sync with data binding
          * espresso does not automatically work with data binding
          * data binding uses a different mechanism, the choreographer class, which synchronizes its view updates