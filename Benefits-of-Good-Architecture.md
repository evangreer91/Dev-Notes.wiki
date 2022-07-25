* organized and modular
   * unidirectional relationships (UI controller knows about view model, but not vise versa)
   * allows us to swap out classes

* easier to debug

* easier to test
   * view models have no reference to activities, fragments or views
   * pure lightweight unit testing

* addresses lifecycle concerns