* organizing your application into concise and distinct features that flow in a highly-usable experience is a critical step
* issues:
   * fitting a lot of unrelated functionality into one fragment class is bad design
   * fragments are destroyed on configuration changes
* application architecture is a way of designing your app's classes and the relationship between them such that the code base is more organized, performing in particular scenarios, and easier to work with
* there are many different architectural styles for android apps
* **MVVM**
   * model-view-viewmodel
   * single multipurpose architectural pattern
* **separation of concerns** - divide code into classes, each with separate, well-defined responsibilities
* We are separating our app into three classes
   * UI Controller 
      * display data and capture OS and user events
      * notified first
      * limited to only user interface related tasks
   * ViewModel
      * actual decision making
      * hold all the data needed for the UI and prepare it for display
      * contains instances of LiveData class
   * LiveData - crucial for communicating information for the ViewModel to the UI controller
