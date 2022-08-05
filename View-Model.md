* issue:
   * all of your UI data is in the fragment
   * activity and all of the fragments in it are destroyed and rebuilt on configuration change
   * onSaveInstanceState is not applicable with a lot of complicated data
* ViewModel class
   * abstract class that holds you app's UI data
   * survives configuration changes
   * specific class that is part of the life cycles library
* connect fragment instance to the ViewModel class. Then, on configuration change, UI data is not lost.
* implementation:
   * add dependency to build.gradle.file

      ```
      implementation 'androidx.lifecycle:lifecycle-extensions:2.2.0'
      ```
   * subclass ViewModel
      * make a new file for view model
      * make a class that extends ViewModel
      * view models get destroyed when the fragment associated with it is destroyed
      * we can override a lifecycle method, **onCleared**

         ```
         class GameViewModel : ViewModel() {
            init {
               Log.i("GameViewModel", "GameViewModel created!")
            }
            
            override fun onCleared() {
               super.onCleared()
               Log.i("GameViewModel", "GameViewModel destroyed!")
            }
         }
         ```
      
   * associate UI controller and ViewModel
      * create a field for the view model
      
         ```
         private lateinit var viewModel: GameViewModel
         ```

      * you never want to construct view models in the fragment
      * rather, you request the view model from a class called **viewModelProvider**
      * we create the view model once and reference the view model on every configuration change

        ```
        viewModel = ViewModelProvider(this).get(GameViewModel::class.java)
        ```

* General Rules of Thumb (ViewModel vs. UI Controller):
   * ViewModel holds data for UI
   * UI controller only displays and gets user/OS events
   * UI controller does NOT make decisions
   * ViewModel should never contain references to fragments, activities or views

* binding stays in UI controller since it references all of the views
* navigation needs access to a nav controller. Nav controller is found by passing in a viewer fragment. Thus, it should remain in the UI controller

* issues view model cannot resolve:
   * View model addresses configuration change issues, but does not address app being terminated
   * there is no way to communicate back to the fragment from the view model