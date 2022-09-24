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
