* create a layout file that the view holder will hold
* make a view holder class to display the layout

   ```
   class ViewHolder(itemView: View): RecyclerView.ViewHolder(itemView) {
      val sleepLength: TextView = itemView.findViewById(R.id.sleep_length)
      val quality: TextView = itemView.findViewById(R.id.quality_string)
      val qualityImage: ImageView = itemView.findViewById(R.id.quality_image)
   }
   ```
* add the view holder class appropriately to all function calls and returns
* in onBindViewHolder, we can set up the view in the view holder based on information in the item
* refactoring improvements:
   * encapsulating in a function
      * select function block
      * go to refactor menu and then extract
      * menu that lets you take existing code and move it to other places
   * add a bind method to the ViewHolder class that sets up the data for each sleep night in the view holder

      ```
      override fun onBindViewHolder(holder: ViewHolder, position: Int) {
         val item = data[position]
         holder.bind(item)
      }

      class ViewHolder private constructor(itemView: View) : RecyclerView.ViewHolder(itemView){
         val sleepLength: TextView = itemView.findViewById(R.id.sleep_length)
         val quality: TextView = itemView.findViewById(R.id.quality_string)
         val qualityImage: ImageView = itemView.findViewById(R.id.quality_image)

         fun bind(item: SleepNight) {
            val res = itemView.context.resources

            sleepLength.text = convertDurationToFormatted(item.startTimeMilli, item.endTimeMilli, res)
            quality.text = convertNumericQualityToString(item.sleepQuality, res)
            qualityImage.setImageResource(when (item.sleepQuality) {
               0 -> R.drawable.ic_sleep_0
               1 -> R.drawable.ic_sleep_1
               2 -> R.drawable.ic_sleep_2
               3 -> R.drawable.ic_sleep_3
               4 -> R.drawable.ic_sleep_4
               5 -> R.drawable.ic_sleep_5
               else -> R.drawable.ic_sleep_active
            })
         }
         ...
      }
      ```

   * add a from method in a companion object that creates the view holder from

      ```
      override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ViewHolder {
         return viewHolder.from(parent)
      }

      class ViewHolder private constructor(itemView: View) : RecyclerView.ViewHolder(itemView){
         val sleepLength: TextView = itemView.findViewById(R.id.sleep_length)
         val quality: TextView = itemView.findViewById(R.id.quality_string)
         val qualityImage: ImageView = itemView.findViewById(R.id.quality_image)

         ...
 
         companion object {
            fun from(parent: ViewGroup): ViewHolder {
               val layoutInflater = LayoutInflater.from(parent.context)
               val view = layoutInflater.inflate(R.layout.list_item_sleep_night, parent, false)
               return ViewHolder(view)
            }
         }
      }
      ``` 
