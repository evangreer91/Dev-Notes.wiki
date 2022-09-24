* Default testing setup:
   * **source sets** are folders containing source for your app
   * three source sets by default: main, test and androidTest
   * app code cannot access testing code
   * tests, along with their associated dependencies, are not included in APK
   * dependencies are scoped with testImplementation and androidTestImplementation
