* storing data for future use
* every Android app has access to a folder it can use to store files and data
* network caching:
   * every time you get a network result keep a copy on disk
   * the next time you query at the same place, load the stored copy from the disk
   * RetroFit can be configured to do this caching
* cache invalidation:
   * data in a cache may not be correct anymore
   * old data needs to be thrown away
   * as complexity grows, we will need more structure for the cache
* the best way to set up a cache with proper controls is to use a SQL database
* we can keep a local database on the device file system