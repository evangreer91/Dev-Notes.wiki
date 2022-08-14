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