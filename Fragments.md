* fragments were introduced in API 11
* Activity provides a frame that contains UI fragments
   * You must create a subclass of fragment to use it
   * we can treat the activity as the entry point to the app
* fragments are manually inflated and return the layout within the onCreateView method
* fragments do not inherit from the context class
   * you need to access the context property within a fragment to have access to AppData typically associated with the context

* Navigation
   * activities in current app and previous app navigated to are arranged in a **back stack**
   * the most recent activity is on the top of the stack
   * the fragments back stack is contained entirely in the activity
      * controlled by a class called the **fragment manager**
      * fragment transaction can optionally be added to the fragment back stack
   
* implementation
   * get binding from inflating the layout in onCreateView

      ```
      val binding: FragmentTitleBinding = DataBindingUtil.inflate(
         inflater, R.layout.fragment_title, container, false
      )
      return binding.root
      ```
   * add fragment to activity layout

      ```
      <fragment
         android:id="@+id/titleFragment"
         android:name="com.example.android.navigation.TitleFragment"
         android:layout_width="match_parent"
         android:layout_height="match_parent"
      />
      ```

   