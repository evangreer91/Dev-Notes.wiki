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
      * DataBindingIdlingResource
          * makes espresso stay in sync with data binding