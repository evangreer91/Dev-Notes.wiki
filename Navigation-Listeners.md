* Navigation listeners are an interface that contains a single method that gets called every time we navigate

* allows us to react and do something during navigation

   ```
   navController.addOnNavigatedListener { nc: NavController, nd: NavDestination ->
      ...
   }
   ```