* integration test for a fragment/view model pair
* fragment tests are visual and thus tests are usually instrumentation test
* FragmentScenario
   * AndroidX test library to create fragments for testing
   * gives control over starting state and lifecycle
* Service Locator pattern
   * we need to save data to the repository that is used by the fragment
   * we cannot use constructor dependency injection for fragments and activities like we did for repoaitories
   * we could use setter dependency injection
       * the drawback of this is you need to set the correct dependency each time that you make an instance of a class
   * a **service locator** is a singleton whose purpose is to store and provide dependencies
      * you can set the correct dependencies for a class in the beginning
      * create a service locator class that is able to construct and store a repository
      * in test classes, the stored repository is swapped out for the test double
      * Implementing the service locator:
         * we want to make sure that we only make one instance of the repository class
         * use the service locator in the application class to ensure this

* Summary
   * FragmentScenario creates the TaskDetailFragment
   * the TaskDetailFragment contains a TaskDetailViewModel
   * the TaskDetailFragment gets the repository from the service locator
   * In testing, the repository is swapped out for a fake repository
   
* Espresso
   * library used to write Android UI test
   * Espresso can interact with views and check their state
   * Espresso statements:
      * static method
      * ViewMatcher
      * ViewAction
      * ViewAssertion

         ```
         onView(withId(R.id.task_detail_complete_checkbox))
            .perform(click())
            .check(matches(isChecked()))
         ```

    * Note: we want to uniquely identify the view being tested
    * there are full range of these components
    * espresso tests can be tripped up by animations, so animations should be disabled
* Mockito
* Testing Navigation