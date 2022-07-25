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
   * LiveData object will always stay the same
   * we need to set up the observation relationship
     
      ```
      viewModel.score.observe(this, Observer { newScore ->
         updateScoreText(newScore)
      }
      ``` 
    * then, we can set the value of score. The UI updates will then be triggered.