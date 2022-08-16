* wrap layout in layout tags, create a data tag block and declare the variables you are planning to bind

   ```
   <data>
      <variable 
         name=”sleep” 
         type="com.example.android.trackmysleepquality.database.SleepNight" />
   </data>
   ```
* you access and use your variables and their properties by using curly braces prefixed with @ sign
* if the data type you are trying to bind matches the type which it is set to, the data binding will work automatically
* we need to update our adapter to load the layout using data binding
   * data binding creates an object that connects, maps and binds two pieces of distant information together at compile time
   * binding object surfaces these bindings
   * RecyclerView does not know anything about binding objects or data binding
   * In the companion object, inflate list item sleep night layout
  
      ```
      val binding = ListItemSleepNightBinding.inflate(layoutInflater, parent, false)
      return ViewHolder(binding)
      ```
   * We can bring up the intention menu. Change the primary constructor of class to ListItemSleepNightBinding
   * update the parameter to "binding" and pass "binding.root" to the parent class

      ```
      class ViewHolder private constructor (val binding: ListItemSleepNightBinding) : RecyclerView.ViewHolder(binding.root) {
         
         ...
         
         find bind(item: SleepNight) {
            val res = itemView.context.resources
            binding.sleepLength.text = convertDurationToFormatted(item.startTimeMilli, item.endTimeMilli, res)
            binding.qualityString.text = convertNumericQualityToString(item.sleepQuality, res)
            binding.qualityImage.setImageResource(...)
         }
         
         ...
      }
      ```
   
