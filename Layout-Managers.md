* Layout managers manage how the items in RecyclerView will be laid out
* RecyclerView comes with out of the box layout managers such as linear layout and grid layout
* For more complicated use cases, we can implement a custom layout manager
* grid layout manager lays out the data as a scrollable grid
   * displays many items on the same row
   * each item takes up what is called one span
   * span count is specified
* Implementing grid layout manager:
   * remove layout manager from layout
   * create a new GridLayoutManager and bind it to RecyclerView
   
      ```
      val manager = GridLayoutManager(activity, 3)
      binding.sleepList.layoutManager = manager
      ```
