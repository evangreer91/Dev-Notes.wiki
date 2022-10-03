* Asynchronous code
   * task timing is not dependent of each other
   * tends to be non-deterministic
   * synchronization mechanism
      * tests are run on a test thread
      * if test is dependent on operations running asynchronously, the test will fail if test executes before
      * synchronization mechanism are ways that we can tell the test execution to wait until the asynchronous work finishes
* Coroutine testing
   * runBlockingTest 
      * ensure that the test thread blocks until all the coroutines it starts are finished
      * runs code in the coroutines immediately and the order in which they were called
   * TestCoroutineDispatcher
      * run any suspend functions
      * run code immediately and allows control over timing
   * part of kotlinx-coroutines-test library
   * runBlocking
      * blocks a thread and waits for coroutines to finish
      * used outside of tests, closer simulation to real code, preferable for fakes
* ViewModelScope
   * coroutine scope controls lifetime of a coroutine
   * viewModelScope provides a special coroutine scope associated with each view model and configured specifically for view models
      * scope is automatically cancelled when the view model is cleared
      * uses the Dispatcher.Main coroutine dispatcher
   * tests need use a test coroutine dispatcher
* MainCoroutineRule
   * classes where you define generic testing code that can execute before, after or during a test
   * we can remove the boilerplate @before and @after code
   * we can use the single test dispatcher for runBlockingTest, mainCoroutineDispatcher.runBlockingTest
   * switching dispatchers
      * a different dispatcher could run after the test ends
      * we want to avoid hard coding the dispatcher
      * we can instead use dependency injection
   * Dispatchers.Unconfined executes tasks immediately, the test coroutine dispatcher is preferred
* Coroutine timing
   * test coroutine dispatcher is executing deterministically and immediately
   * pauseDispatcher pauses the execution of the coroutine scope
   * resumeDispatcher resumes the execution of the coroutine scope
* Error testing
   * important to test when something goes wrong such as an error or some sort of edge case
   * general strategy is to get the test double to return an error
      * create an error flag
      * if flag is true, fake should return an error
      * write error test, setting flag
* Testing Room
   * DAO unit tests
      * instrumented tests - we want to test SQLite on device
      * we need to create an instance of the database
          * inMemoryDatabaseBuilder - completely deleted once the process is killed for testing
      * be sure to close the database using database.close()
