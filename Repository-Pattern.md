* Repository will provide a unified view of our data from several sources
* data will come from the network and the database to be combined in the repository
* Repository provides an interface behind with details are hidden
* Repository manages data in the cache
   * repository will have logic to take a network result and update the database to make sure it is up to date
   * classes that use the repository don't have to care how the cache is managed
   * classes observe the live data that gets updated at the appropriate times 