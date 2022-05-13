* Nesting navigators is much like nesting regular components
* Consider the following:

   ```
   Stack.Navigator
      Home (Tab.Navigator)
         Feed (Screen)
         Messages (Screen)
      Profile (Screen)
      Settings (Screen)
   ```

* Keep in mind:
   * Each navigator keeps its own navigation history
   * Each navigator has its own options
      * option in child navigator won't affect the title shown in a parent navigator
   * Each screen in a navigator has its own params
      * any params passed to a screen are in the `route` prop of that screen
      * if you need access to params, you can use `React Context` API
   * Navigation actions are handled by current navigator and bubble up if couldn't be handled
   * Navigator specific methods are available in navigators nested inside
      * if you need to dispatch actions to nested child navigators, use `navigator.dispatch`
   * Nested navigators don't receive parent's events
      * to receive events from parent navigator, you can explicitly listen to parent's event using `navigation.getParent`

      ```
      const unsubscribe = navigation.getParent().addListener('tabPress', (e) => {
         //Do something
      })
      ```
   * Parent navigator's UI is rendered on top of child navigator
      * important consideration when deciding how to nest your navigators 

