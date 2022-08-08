* create an abstract database holder class annotated with database
* class has a method that either creates an instance of the database if it doesn't exist or returns a reference to an existing database
* implementation:
   * create a public abstract class that extends Room database
   * create Database
   * associate with DAO
   * get reference to database

```
@Database(entities = [SleepNight::class], version = 1, exportSchema = false)
abstract class SleepDatabase : RoomDatabase() {
    abstract val sleepDatabaseDao: SleepDatabaseDao

    companion object {
        @Volatile
        private var INSTANCE: SleepDatabase? = null

        fun getInstance(context: Context): SleepDatabase {
            synchronized(this) {
                var instance = INSTANCE

                if(instance == null) {
                    instance = Room.databaseBuilder(
                                context.applicationContext,
                                SleepDatabase::class.java,
                                "sleep_history_database"
                    )
                        .fallbackToDestructiveMigration()
                        .build()
                    INSTANCE = instance
                }
                return instance
            }
        }
    }
}
```