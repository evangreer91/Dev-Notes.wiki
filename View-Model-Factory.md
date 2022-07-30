* we can pass information into view models to be used on initialization
* adding a constructor for the view model
   * you don't manually construct the view model, the view model providers does
   * **View model factory** - a class that knows how to create view models
   

* implementation:
   * create a view model that takes in a constructor parameter

      ```
      class ScoreViewModel(finalscore: Int) : ViewModel() {}
      ```
   * make a view model factory for view model in a separate file

      ```
      class ScoreViewModelFactory(private val finalScore: Int) : ViewModelProvider.Factory {
         override fun <T : ViewModel?> create(modelClass: Class<T>): T {
            if (modelClass.isAssignableFrom(ScoreViewModel::class.java)) {
               // TODO Construct and return the ScoreViewModel
            }
            throw IllegalArgumentException("Unknown ViewModel class")
         }
      }
      ```
   * have factory construct view model with constructor parameter

      ```
      return ScoreViewModel(finalScore) as T
      ```
   * add view model factory to call to view model providers

      ```
      private lateinit var viewModel: ScoreViewModel
      private lateinit var viewModelFactory: ScoreViewModelFactory

      viewModelFactory = ScoreFragmentArgs.fromBundle(arguments).score
      viewModel = ViewModelProvider(this, viewModelFactory).get(ScoreViewModel::class.java)
      ```
