* Default testing setup:
   * **source sets** are folders containing source for your app
   * three source sets by default: main, test and androidTest
   * app code cannot access testing code
   * tests, along with their associated dependencies, are not included in APK
   * dependencies are scoped with testImplementation and androidTestImplementation
* Unit test setup:
   * annotated with @test
   * code statement that runs the test is an **assertion**
   * written in the jUnit testing library

      ```
      class ExampleUnitTest {
         @Test
         fun addition_isCorrect() {
            assertEquals(4, 2 + 2)
            assertEquals(3, 1 + 2)
         }
      }
      ```
* test vs. androidTest
   * test
      * local tests
      * run on the JVM and dont require emulator or device
   * androidTest
      * instrumented tests
      * real or emulated devices
   * **fidelity** - how "real world" the test is
* Test Driven Development
   * write tests for what the code was supposed to do
   * run tests first to failure then code the solution
   * protects from the same bugs happening twice
* Strategies for Readable Tests
   * Naming
      * subjectUnderTest_actionOrInput_resultState
   * Given/When/Then test structure
   * assertion framework
      * Hamcrest or Truth
* Test Scope
   * unit tests ~ 70%
      * single function or class
      * helps pinpoint failure
      * low fidelity
   * integration tests ~ 20%
      * several classes or a single feature
      * ensure classes work together
      * can be local or instrumented
   * end-to-end tests ~ 10%
      * large portions of the app
      * high fidelity
      * simulates real usage, almost always instrumented
   * ability to test is inherently tied to app architecture
   * strategies
      * test what is easy to test
      * write end-to-end tests
      * architecture for new features
      * refactor when you have tests
* View Model testing
   * pure view model unit tests are run locally
   * construct a new view model without the view model provider or associated fragment or activity
   * constructor may be an Android view model that requires an application context
   * AndroidX test libraries
      * collection of libraries for testing
      * provides Android components for tests
      * used in both local and instrumented tests
          * Behind the scenes, robolectic library or device will be used to run the tests
   * Robolectric library creates a simulated Android environment for local tests
   * test runner is a JUnit component that runs tests
* Live Data Testing
   * InstantTaskExecutorRule
      * JUnit rule that allows you to define some code that runs before and after each test runs
      * runs all architecture components related background jobs in the same thread
      * ensures that the test results happen synchronously and in a repeatable order
   * observe LiveData
      * in the test, we don't have a lifecycle owner with which to observe the live data
      * **observeForever** method - ensures that your live data is constantly observed without needing a lifecycle owner
      * to avoid writing a lot of boilerplate code, you can add the LiveDataTestUtil class
   
