* end-to-end tests will boot up the entire activity with the real repository
* Black box tests - written without knowing about the implementation
* Espresso is great for this purpose
* We need to sometimes provide our own synchronization mechanism
   * Espresso idling resource
      * tracks whether application is busy or idle for espresso
      * if application is idle, espresso can continue testing
      * if application is working, espresso will wait until idle