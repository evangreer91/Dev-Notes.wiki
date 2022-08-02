* traversing the view hierarchy at runtime can slow down the application
* data binding allows us to connect a layout to an activity or fragment at compile time
* compiler generates a helper class called a binding class when the activity is created
* then, the views are accessed through the binding class without any extra overhead
* implementation:
   * In build.gradle file of the app, enable data binding

      ```
      buildFeatures {
         dataBinding true
      }
      ```
   * wrap our activity or fragment in a layout tag
      
      ```
      <layout
         xmlns:android="http://schemas.android.com/apk/res/android"
         xmlns:app="http://schemas.android.com/apk/res-auto">
         ...  
      </ layout>
      ```

   * in activity, we create a variable for the binding object

      ```
      private lateinit var binding: ActivityMainBinding
      ```

   * we can then access views through binding
      
      ```
      binding.doneButton.setOnClickListener {
         ....
      }
      ```