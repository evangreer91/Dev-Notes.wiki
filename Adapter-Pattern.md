* converts on interface into another
* design patterns are common ways to design software to solve common problems
* adapter adapts our data into something that can be used by RecyclerView
* no changes are required for room database or view model
* adapter interface:
   * adapter needs to know how many items are available
   * provide a way to draw a specific item
   * provide a way to create a new view for an item
* process:
   * adapter will ask how many items there are
   * adapter will draw items until screen is full
   * as items go off the screen, they are recycled and a new item is drawn
* RecyclerView does not interact with views but rather **ViewHolders**
* ViewHolders
   * hold views
   * store information for RecyclerView
   * implementation detail of RecyclerView
* Adapter will provide a new ViewHolder for each item on screen and items will be drawn into this ViewHolder 