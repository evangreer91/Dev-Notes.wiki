* View Holder can be thought of as an implementation detail of the RecyclerView
* we call **notifyDataSetChanged** to tell the RecyclerView that an item has changed
   * RecyclerView has to re-bind and re-draw every view
   * this can cause poor performance for the app
* we need to tell RecyclerView exactly what changed
* **DiffUtil** - Helper class for RecyclerView adapters that calculates changes in lists and minimizes modifications
   * find items that were added, removed, or changed
   * use **Myers diff** algorithm to find the minimum number of changes to make from the old list to produce the new list


