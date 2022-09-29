* repository is dependent on:
   * local data source (database)
   * remote data source (network)
* reasons for testing repository independently
   * dependencies may need to run on a device
   * code in dependencies can be flaky
      * flaky tests are tests that when run repeatedly on the same code, sometimes pass and sometimes fail 
   * we lose the ability to diagnose which code is at fault
* test double
   * version of a class specific for testing
   * fakes - working implementation, unsuitable for production, in-memory hash map
* dependency injection
   * provide data sources to the class without hard coding them
   * constructor injection vs. setter injection
   * dependency injection libraries such as Dagger 2
