* navigation controller has a UI library called navigation UI
* navigation UI needs access to the navigation controller
   * use the find navController method that takes the activity and the NavHostFragment id as parameters

   ```
   val navController = this.findNavController(R.id.myNavHostFragment)
   NavigationUI.setupActionBarWithNavController(this, navController)
   ```

   * activities have a onSupportNavigateUp method that our app can override
   * use control + O to bring override methods to browse
   * onSupportNavigateUp is where we need to make navigation handle what happens when up is pressed

   ```
   override fun onSupportNavigateUp(): Boolean {
      val navController = this.findNavController(R.id.myNavHostFragment)
      return navController.navigateUp()
   }
   ```
