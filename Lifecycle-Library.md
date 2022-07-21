* simplifies working with activity and fragment lifecycles

* before the library, the only way to interact with a fragment or activity lifecycle was through callback methods

* lifecycle is an actual object
   * object can be queried and checked for state
   * **lifecycleOwner** interface - class that has a lifecycle
   * **lifecycleObserver** interface - allow objects to observe LifeCycleOwner

* Observer pattern
   * object called the subject keeps track of a list of other objects called **observers**
   * observers are watching or observing the **subject**
   * when the state of the subject changes, it notifies observers of the change

* setup:
   * Make class a LifecycleObserver

      ```
      class DessertTimer(lifecycle: LifeCycle): LifecycleObserver {
         ...
      }
      ```

   * pass in the lifecycle

      ```
      dessertTimer = DessertTimer(this.lifecycle)
      ```

   * set up observer relationship

      ```
      init {
         lifecycle.addObserver(this)
      }
      ```

   * annotate methods appropriately

      ```
      @OnLifecycleEvent(Lifecycle.Event.ON_START)
      fun startTimer() {
         ...
      }

      @OnLifecycleEvent(Lifecycle.Event.ON_STOP)
      fun stopTimer() {
         ...
      }
      ```
   * remove associated function calls