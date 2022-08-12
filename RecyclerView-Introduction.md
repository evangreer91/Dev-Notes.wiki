* A list or grid is one of the most common UI patterns in Android applications
* RecyclerView
   * efficient even when displaying extremely large lists
   * supports displaying complex items
   * highly customizable
* RecyclerView is efficient in a few ways:
   * uses an adapter pattern to minimize the work it does when drawing a list
   * it will only do work to process or draw items currently visible on the screen
   * reuses or recycles as much as it can when view goes off screen
   * only the item that changes is updated and re-rendered
* ListView and GridView are simpler but less powerful than RecyclerView