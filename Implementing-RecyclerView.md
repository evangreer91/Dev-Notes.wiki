* Replace ScrollView with RecyclerView 
* use constraint layout to position the recycler view to take up the remaining screen
* use app layoutManager to sat we want the linear layout manager - list of full width rows

   ```
   <androidx.recyclerview.widget.RecyclerView
      android:id="@+id/sleep_list"
      android:layout_width="0dp"
      android:layout_height="0dp"
      app:layout_constraintBottom_toTopOf="@+id/clear_button"
      app:layout_constraintEnd_toEndOf="parent"
      app:layout_constraintStart_toStartOf="parent"
      app:layout_constraintTop_toBottomOf="@+id/stop_button"
      app:layoutManager="androidx.recyclerview.widget.LinearLayoutManager" />
   ```
* Now, we need to create an adapter to adapt our data to be used by RecyclerView

   ```
   class SleepNightAdapter: RecyclerView.Adapter<TextViewHolder>() 
   ```
* the goal of this adapter is to take a list of SleepNights and adapt it to something RecyclerView can use to display on screen
* lets make a data list that will be processed

   ```
   var data = listOf<SleepNight>()
   ```
* RecyclerView wont use data directly
* We will use the adapter to expose or adapt the data into the RecyclerView
* RecyclerView needs to know how many items it's displaying

   ```
   override fun getItemCount() = data.size
   ```
* We need to tell recyclerView how to actually draw an item
* We override onBindViewHolder
* it takes a holder and a position to bind

   ```
   override onBindViewHolder(holder: TextItemViewHolder, position: Int) {
      val item = data[position]
      holder.textView.text = item.sleepQuality.toString()
   }
   ```