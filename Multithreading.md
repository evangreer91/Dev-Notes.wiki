* multiple hardware processors that each run processes concurrently
* Multithreading - to use processors more efficiently, operating system can enable an application to create more than one thread of execution within a process
* scheduler takes into account things such as priorities and makes sure each thread is run and finished
* dispatcher that sets up threads and specifies context
* user facing applications usually have a main thread that runs the foreground and dispatches other threads running in the background
   * the UI thread needs to run smooth (60 frames per second)
   * we should never perform long running operations on the main thread 