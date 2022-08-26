* the database is the single source of truth
   * the application UI needs to pull information from the database set up for caching
   * When a network result comes in, write it to the database
   * UI will get notified about the database changes and refresh the content on screen
* we ensure the offline cache is always up to date
* if there is no network, we can show the latest result from the database
* What happens when you need to change a value stored
   * to avoid data getting out of sync, delay updating values in the offline cache until after the server lets you know the data is saved
   * this ensures the offline cache always holds the correct data
   * we can go back to the previous version if the server fails to save  
