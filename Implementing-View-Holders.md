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
