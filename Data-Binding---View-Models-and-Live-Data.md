* data binding is used as a type safe way to get views

* the real power of data binding comes from taking data and binding it to a view object

* currently, UI controller acts as a relay between the data in the ViewModel and the views in the XML layout

* view model holds a lot of your UI data so it is a great object to pass into the data binding

* Then, you can automate some of the communication between the ViewModel and the views so you can remove the UI controller's involvement

* Implementation:
   * pass the view models into the appropriate fragment xml files
      * in game_fragment.xml

         ```
         <data>
            <variable
               name="gameViewModel"
               type="com.example.android.guesstheword.screens.game.GameViewModel" />
         </data>
         ```
      * in game fragment, pass in view model to binding

         ```
         binding.gameViewModel = viewModel
         ```
   * we can use this to clean up some of our code
      * replacing the onClickListeners by setting up them in the xml
         ```
         <Button
            ...
            android:onClick="@{() -> gameViewModel.onSkip()}"
         />
         ```
       * data binding expression is used to call a method

* Data Binding - Live Data
   * observers in the fragment connect the data and the views in the layout
   * We can set the life cycle owner of the binding to the fragment. We can now use LiveData to automatically update data binding layouts.
      
      ```
      binding.setLifeCycleOwner(this)
      ```
   * in game fragment XML, we can set the text of Word text view

      ```
      android:text="@{gameViewModel.word}"
      ```
   * we are actually setting the text to the LiveData object. This will display the current value of word LiveData.
   * we can then remove the observer code
   