* Navigation Graph - create resource of type navigation
* NavHostFragment
   * fragment provided by navigation
   * gives navigation control over which fragment is displayed in the activity
   * acts as a host for each one of the fragments in the activity navigation graph

   ```
   <fragment 
      android:id="@+id/myNavHostFragment"
      android:name="com.example.android.navigation.navHostFragment"
      android:layout_width="match_parent"
      android:layout_height="match_parent"
      app:defaultNavHost="true"
      app:navGraph="@navigation/navigation"
   />
   ```

* Fragments in a graph are connected by an action
   * actions represent possible paths
   * actions need to be triggered
* Navigation host fragment is the parent in the view hierarchy
* Navigation provides us a helper function called findNavController that takes a view, finds the nav host fragment, and returns the navigation controller for that nav host fragment

   ```
   binding.playButton.setOnClickListener { view: View ->
      Navigation.findNavController(view).navigation(R.id.action_titleFragment_to_gameFragment)
   }
   ```
* we can refactor the code to make it a bit nicer
   * Android KTX includes extension functions that make the code more idiomatic
   
   ```
   binding.playButton.setOnClickListener (
      Navigation.createNavigateOnClickListener(R.id.action_titleFragment_to_gameFragment)
   )
   ```

