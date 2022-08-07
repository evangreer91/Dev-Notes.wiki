* Entity represents an object or concept to store in the database
   * entity class defines a table
   * each instance is stored as a table row
   * each property defines a column

* query is a request for data or information from a database table or tables or a request to perform some action
* we define each entity as a data class and interactions as an interface, then use annotations to add metadata to both
* Room uses these annotated classes to create tables in a database and queries that act on the database
* Implementation:

   ```
   @Entity(tableName = "daily_sleep_quality_table")
   data class SleepNight(
      @PrimaryKey(autoGenerate = true)
      var nightId: Long = 0L,

      @ColumnInfo(name = "start_time_milli")
      val startTimeMili: Long = System.currentTimeMillis(),

      @ColumnInfo(name = "end_time_milli")
      var endTimeMilli: Long = startTimeMilli,

      @ColumnInfo(name = "quality_rating")
      var sleepQuality: Int = -1)
   ```
   *  we annotate the whole class with entity
      * by default, we use the class name as the name of the table
   *  we annotate nightId as the primary key and have it auto generated
   *  we annotate the remaining properties with column info

