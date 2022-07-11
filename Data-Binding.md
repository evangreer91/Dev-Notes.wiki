* find view by ID traverses the view hierarchy everytime to get a reference at _run time_

* for a large or deep view hierarchy, this can take enough time that it can slow down the app for the user

* **data binding** - allow us to connect a layout to an activity or fragment at _compile time_
   * compiler generates a helper class called a binding class when the activity is created
   * we can access the views through the generated binding class without extra overhead

* the binding object surfaces these bindings to you created by the compiler

* updating data and then updating the data displayed in views is cumbersome and a source of error. Keeping data in the view also violates separation of data and presentation.

* the setup:
   * data is kept in a data class
   * you add a data block to the layout to identify data as variables to use with the views
   * compiler generates a binding object that binds the views and data
   * reference and update data through the binding object
  
* Binding views to data sets a foundation for more advanced techniques using data binding 

