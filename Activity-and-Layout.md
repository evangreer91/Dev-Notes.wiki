* activity is a core android class which is responsible for drawing app user interface and receiving input events

* activities have an associated layout file
   * text, images and buttons are called views
   * activity and layout are connected through **layout inflation**
      * views are inflated into kotlin view objects in memory

* view objects are organized into a view hierarchy
   * you can give the view object a unique ID
   * a generate class called R contains integer constants for each unique ID
   * use findViewById() to get the view object by ID

* view bind has replaced findViewById in Android Studio 3.6
   * generates a binding object for each XML layout

   ```
   // Creating a binding object for the main_activity.xml layout
   binding = ActivityMainBinding.inflate(layoutInflater)

  // Referencing a view with the ID roll_button
   binding.rollButton
   ```