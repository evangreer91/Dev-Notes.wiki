* We can make a LiveData to represent an event
* An event happens once and then it's done until its triggered again
* implementation:
   * make an LiveData object representing the event

      ```
      private val _eventGameFinish = MutableLiveData<Boolean>()
      val eventGameFinish: LiveData<Boolean>
         get() = _eventGameFinish
      ```
   * initialize the LiveData object as false

      ```
      init {
         _eventGameFinish.value = false
         ... 
      }
      ```

   * change value of eventGameFinish to true to signal game as finished
   
      ```
      _eventGameFinish.value = true
      ```
   * add observer to observe eventGameFinish

      ```
      viewModel.eventGameFinish.observe(this, Observer { hasFinished ->
         if(hasFinished) {
            gameFinished()
         }
      })
      ```

   * we are recreating a new UI controller which is triggering eventGameFinish
   * we need to tell the viewModel that game is finished
   
      ```
      fun onGameFinishComplete() {
         _eventGameFinish.value = false
      }
      ```

      ```
      viewModel.eventGameFinish.observe(this, Observer { hasFinished ->
         if(hasFinished) {
            gameFinished()
            viewModel.onGameFinishComplete()
         }
      })
      ```