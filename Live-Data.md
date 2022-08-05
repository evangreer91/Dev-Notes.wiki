* What is LiveData?
   * observable data holder class that is also lifecycle aware
   * wraps around subdata
   * LiveData class is observable
      * subject is the LiveData object, observers are the UI controllers
      * state change occurs when data wrapped by LiveData object changes
* implementation:
   * we convert to a liveData wrapped value
   
      ```
      val score = MutableLiveData<Int>()
      ```
   * liveData is initialized as null. We can set the value in the int block:

      ```
      int {
         ...
         score.value = 0
      }
      ```
   * since score.value is a nullable type, we need to add the appropriate null checks and null safety

      ```
      fun onSkip() {
         score.value = (score.value)?.minus(1)
         nextWord()
      }
      ```

   * LiveData object will always stay the same
   * we need to set up the observation relationship
      * reference liveData
      * we need to pass in a lifecycle owner, UI controller associated with the liveData
      * anonymous observer object that gets triggered anytime live data changes
     
         ```
         viewModel.score.observe(this, Observer { newScore ->
            binding.scoreText.text = newScore.toString()
         }
         ```

      * we need to update any score references to reference the live data object and do the appropriate null checks

         ```
         action.setScore(viewModel.score.value ?: 0)
         ``` 
   * then, we can set the value of score. The UI updates will then be triggered.

* **Lifecycle awareness**:
   * Aware of UI controller lifecycle state
   * uses this information to interact intelligently with your fragments and activities
   * UI controller off-screen, no updates
   * UI controller back on-screen, get current data
   * new UI controller observes and gets current data
   * If UI controller gets destroyed, it will clean up the connection automatically