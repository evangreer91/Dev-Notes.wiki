1. Add the Navigation Graph Resource
   * create resource of type navigation
2. Add the NavHostFragment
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
      * needs to know which navigation graph resource to use
      * set defaultNavHost to true which means that navigation host will intercept the system back key

3. Add fragments to the navigation graph
4. Connect fragments in the graph with action

   * Fragments in a graph are connected by an action
      * actions represent possible paths
      * actions need to be triggered
   * actions are created in the navigation graph

5. Create onClickListener

   * create an onClickListener to trigger specific action

      ```
      binding.playButton.setOnClickListener { view: View -> 
         ...
      }
      ```
6. Find an instance of the navigation controller

   * Navigation host fragment is the parent in the view hierarchy
   * Navigation provides us a helper function called **findNavController** that takes a view, finds the nav host fragment, and returns the navigation controller for that nav host fragment

      ```
      Navigation.findNavController(view)
      ```
7. Navigate with our action
   * we use the navigation controller to navigate with our action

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

