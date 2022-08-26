* it is a good practice to separate objects that deal with data transfer, app logic, and dealing with the database
* convenience methods are written to convert between object types
* Data transfer object
   * in network package
   * parses results from the network
   * contain extra logic that is not relevant to what they represent
* Domain object
   * data that the app uses internally
   * don't share them over the network or to the database
   * server can completely change its result without impacting the app
* database object
   * responsible for saving and loading results from the database
   