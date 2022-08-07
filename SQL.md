* SQL database
   * stores data in fields defined by a row and column
   * fields contain data, references to other fields, references to other tables
   * each row contains one entity idenfied by a unique ID (usually used as the primary key)
   * each column is identified by a name that is unique per table

* SQLite implements an SQL database engine that is self-contained, serverless, requires no configuration, and transactional

* use query language to interact with the database

* Data Access Object (DAO) provides convenient methods for inserting, deleting, and updating the database

* query:

   ```
   SELECT columns FROM table WHERE column="value"
   ```

   * columns - selected columns to return, use * to return all columns
   * table - specify which table from which to get results
   * WHERE keyword precedes optional conditions that have to be met by returned results
