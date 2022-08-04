* most common menu type is the overflow menu

1. create a menu xml resource and name appropriately
2. In the layout, we can add menu items to the menu using the design tab
   * for each item, the id will tell navigation which fragment to navigate to
   * give menu item an appropriate title
3. Place menu in appropriate fragments
   * In onCreateView,

      ```
      setHasOptionsMenu(true)
      ``` 

* menus are created from menu XML resources
   * we can then add menu items in the design tab
   * for each item, the id of the fragment destination will tell navigation where to navigate to
   * we need to place the menu in the appropriate fragments
   * we need to tell Android that we are going to have a menu associated with our fragment

      ```
      setHasOptionsMenu(true)
      ```
 
   * menus are created in a method called onCreateOptionsMenu
   * you need to inflate the menu using the inflater

      ```
      override fun onCreateOptionsMenu(menu: Menu?, inflater: MenuInflater?) {
         super.onCreateOptionsMenu(menu, inflater)
         inflater?.inflate(R.menu.overflow_menu, menu)
      }
      ```

   * when a menu item is selected, the fragments onOptionsItemSelected method will be called
   * navigation UI has a function that can help us navigate to the fragment
   * super.onOptionsItemSelected is added to handle menu items that do not involve navigation

   
      ```
      override fun onOptionsItemSelected(item: MenuItem?): Boolean {
         return NavigationUI.onNavDestinationSelected(item!!,
            view!!.findNavController())
         || super.onOptionsItemSelected(item)
      }
      ```

* menus are often used to navigate to multiple destinations and there is no way to specify different actions for each menu item. Thus, we usually navigate directly to destinations.
   