* find view by ID traverses the view hierarchy everytime to get a reference at _run time_

* for a large or deep view hierarchy, this can take enough time that it can slow down the app for the user

* **data binding** - allow us to connect a layout to an activity or fragment at compile time
   * compiler generates a helper class called a binding class when the activity is created'
   * we can access the views through the generated binding class without extra overhead

