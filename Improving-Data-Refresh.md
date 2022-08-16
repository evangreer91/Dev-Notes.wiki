* View Holder can be thought of as an implementation detail of the RecyclerView
* we call **notifyDataSetChanged** to tell the RecyclerView that an item has changed
   * RecyclerView has to re-bind and re-draw every view
   * this can cause poor performance for the app
* we need to tell RecyclerView exactly what changed
* **DiffUtil** - Helper class for RecyclerView adapters that calculates changes in lists and minimizes modifications
   * find items that were added, removed, or changed
   * use **Myers diff** algorithm to find the minimum number of changes to make from the old list to produce the new list
* Implementation:
   * add SleepNightDiffCallback that extends ItemCallback class to figure out the difference between two items

      ```
      class SleepNightDiffCallback: DiffUtil.ItemCallback<SleepNight>() {
         ...
      }
      ```

   * override areItemsTheSame and areContentsTheSame to check if items are the same and if contents are the 
   same
   
      ```
      override fun areItemsTheSame(oldItem: SleepNight, newItem: SleepNight): Boolean {
         return oldItem.nightId == newItem.nightId
      }

      override fun areContentsTheSame(oldItem: SleepNight, newItem: SleepNight): Boolean {
         return oldItem == newItem
      }
      ```
   * A RecyclerView that holds a list of items is an incredibly common pattern
   * We can use the listAdapter class to build a recycler view adapter that is backed by a list
   * list adapter will take care of keeping track of the list and notifying the adapter when the list is 
   updated
   
      ```
      class SleepNightAdapter: ListAdapter<SleepNight, SleepNightAdapter.ViewHolder>(SleepNightDiffCallback()) {
         ...
      }
      ```
   * ListAdapter will take care if keeping track of the list for us. Thus, we can delete the data field.
   * ListAdapter can figure out the item count for us too. Thus, we don't have to override getItemCount()
   * ListAdapter provides a method, **getItem()**, that can be used to get an item

      ```
      override fun onBindViewHolder(holder: ViewHolder, position: Int) {
         val item = getItem(position)
         holder.bind(item)
      }
      ```

   * **submitList()** can be used in the observer to tell adapter a new version of the list is available

      ```
      sleepTrackerViewModel.nights.observe(viewLifecycleOwner, Observer {
         it?.let {
            adapter.submitList(it)
         }
      })
      ```
   
   
