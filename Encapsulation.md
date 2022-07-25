* allowing fields to be publicly editable
   * introducing bugs is easier
   * hunting down bugs become harder
* notion of restricting direct access to an object's fields
* expose a public set of methods that modify private internal fields
* lets encapsulate our live data:
   * LiveData is not mutable - you can read but not set
   * we can use a backing property to allow us to return something from a getter other than the exact object

      ```
      private val _score = MutableLiveData<Int>()
      val score : LiveData<Int>
         get() = _score
      ```