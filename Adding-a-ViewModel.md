* create a class that extends AndroidViewModel

   ```
   class SleepTrackerViewModel(
      val database: SleepDatabaseDao,
      application: Application) : AndroidViewModel(application){
   }
   ```
   * takes application context as a parameter
   * we pass in an instance of the DAO

* we need a factory to instantiate the view model and provide it with a data source
* we need the DAO to access the table that we need from the database
* We also need to make sure there is a database when the view model is created
* the view model factory provides the database dependency to the view model
* In the fragment
   * we need a reference to the application that this fragment is attached to
  
      ```
      val application = requireNotNull(this.activity).application
      ```

   * we need a reference to a data source via a reference to the DAO

      ```
      val dataSource = SleepDatabase.getInstance(application).sleepDatabaseDao
      ```
   * we can create an instance of the view model factory and pass in the data source as well as the application

      ```
      val viewModelFactory = sleepTrackerViewModelFactory(dataSource, application)
      ```
   * we can ask the view model provider for the view model
   * we pass in our view model factory and request an instance of the view model

      ```
      val sleepTrackerViewModel =
         viewModelProviders.of(
            this, viewModelFactory).get(SleepTrackerViewModel::class.java)
      ```
   * we need to finish setting up our data binding
   * we need to connect the view model to our user interface
   * we specify the current activity as the life cycle owner of the binding

      ```
      binding.setLifecycleOwner(this)
      ```
   * this is necessary so that the binding can observe live data
* Our layout needs to know about the view model
   * create a variable that references the view model class
      
      ```
      <data>
         <variable
            name="sleepTrackerViewModel"
            type="com.example.android.trackmysleepquality.sleeptracker.SleepTrackerViewModel" />
      </data>
      ```

* Finally, we set the variable in our layout which we access through the binding object

   ```
   binding.sleepTrackerViewModel = sleepTrackerViewModel
   ```
