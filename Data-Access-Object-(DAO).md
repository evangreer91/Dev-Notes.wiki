* we define and call functions that map to SQL queries
* we define those mappings using annotations and Room creates the necessary code for you
* DAO annotations:
   * @Insert
   * @Delete
   * @Update
   * @Query
* Room creates all the code to map between the database queries and ktolin functions
* We can then call the functions in our Kotlin code
* under the hood the query is executed against the database
* implementation:
   * create annotated interface
      
      ```
      @Dao
      interface SleepDatabaseDao {
         ...   
      }
      ```
   * add annotate insert method
     
     ```
     @Dao
     interface SleepDatabaseDao {
        @insert
        fun insert(night: SleepNight)
        ...
     }
     ```
   * add annotated get() method that gets a night by key
  
      ```
      @Query("SELECT * from daily_sleep_quality_table WHERE nightId = :key")
      fun get(key: Long): SleepNight
      ```
   * add annotated clear() method and query

      ```
      @Query("DELETE FROM daily_sleep_quality_table")
      fun clear()
      ```
   * add annotated getAllNights() method and query

      ```
      @Query("SELECT * FROM daily_sleep_quality_table ORDER BY nightID DESC")
      fun getAllNights(): LiveData<List<SleepNight>>
      ```
   * add annotated getTonight() method and query

      ```
      @Query("SELECT * FROM daily_sleep_quality_table ORDER BY nightId DESC LIMIT 1")
      fun getTonight(): SleepNight?
      ```