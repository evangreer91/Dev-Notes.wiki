* add separate fragments and associated actions for each condition
* onClickListener is connected to the submit button
* we need to add the correct navigate statements. You need to find the navController from the view and then navigate to the action.

   ```
   view.findNavController.navigate(R.id.action_gameFragment_to_gameWonFragment)
   view.findNavController.navigate(R.id.action_gameFragment_to_gameOverFragment)
   ```