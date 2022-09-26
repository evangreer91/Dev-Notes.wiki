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
