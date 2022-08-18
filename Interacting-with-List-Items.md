* clicking an item and seeing its details is a very common use case
* we can achieve this by adding click listeners
* we can put click listeners in the view holders and handle the clicks in the view model
* implementation:
   * create a listener class that will listen for clicks and pass on the related data for processing clicks to the fragment
   * onClick method in this listener will be triggered with the selected item
   * this callback will be used to have the view holder inform the fragment that a click happened 

      ```
      class SleepNightListener(val clickListener: (sleepId: Long) -> Unit) {
         fun onClick(night: sleepNight) = clickListener(night.nightId)
      }
      ```
   * Note the sleep night listener does not deal with views at all
   * the sleep night id gives us the ability to access data anytime we want
   * we need to have a reference to our click listener from the layout so we can call it from data binding

      ```
      <variable 
         name="clickListener"
         type="com.example.android.trackmysleepquality.sleeptracker.SleepNightListener" />
      ```

   * Now, we need to tell the view to call your click listener
   * bind the click and pass the selected sleep object to the click listener each time the user clicks an item

      ```
      android:onClick="@{() -> clickListener.onClick(sleep)}"
      ``` 
   * We need a reference to a click listener for data binding to know where to actually call on click
   * adapter does not care about how clicks are handled
  
      ```
      class SleepNightAdapter(val clickListener: SleepNightListener): ListAdapter<SleepNight, SleepNightAdapter.ViewHolder>(SleepNightDiffCallback()) {
         ...
      }
      ```
   * we need to tell data binding about our click listener
   * edit holder.bind to pass the click listener through to the view holder

      ```
      overide fun onBindViewHolder(holder: ViewHolder, position: Int) {
         holder.bind(getItem(position)!!, clickListener)
      }
      ```
   * in view holder, pass the click listener to the binding object
  
      ```
      fun bind(item: SleepNight, clickListener: SleepNightListener) {
         binding.sleep = item
         binding.clickListener = clickListener
         binding.excutePendingBindings()
      }
      ```
   * in the fragment, we need to provide the sleep night listener call back for onClick

      ```
      val adapter = SleepNightAdapter(SleepNightListener { nightId ->
         Toast.makeText(context, "${nightId}", Toast.LENGTH_LONG).show()
      })
      ```
      