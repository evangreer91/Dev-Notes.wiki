* issue:
   * all of your UI data is in the fragment
   * activity and all of the fragments in it are destroyed and rebuilt on configuration change
   * onSaveInstanceState is not applicable with a lot of complicated data
* ViewModel class
   * abstract class that holds you app's UI data
   * survives configuration changes
   * specific class that is part of the life cycles library
* connect fragment instance to the ViewModel class. Then, on configuration change, UI data is not lost.
* implementation:
   * add dependency
      * add to build.gradle.file

         ```
         implementation 'androidx.lifecycle:lifecycle-extensions:2.2.0'
         ```
   * subclass ViewModel
   * associate UI controller and ViewModel