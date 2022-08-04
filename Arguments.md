* fragments contain arguments in the form of an Android bundle, a key-value store
* to pass parameters between fragments
   * create an instance of the argument bundle class in fragment A

      ```
      val argBundle = Bundle()
      ```
   * push in associated data as key-value pairs

     ```
     argBundle.putString(NAME_KEY_STRING, "content")
     argBundle.putInt(SERIAL_KEY_INT, 42)
     ```
   * set the data into arguments of fragment B

      ```
      val fragment = FragmentB()
      fragment.arguments = argBundle
      ```
* Safe args is a gradle plugin that generates code to help guarantee that the arguments on both sides match up
* Implementation:
   * we need to add the navigation Safe Args Gradle plugin dependency into the project Gradle file

      ```
      classpath "android.arch.navigation:navigation-safe-args-gradle-plugin:$navigationVersion"
      ```

   * add the following plugin statement to the app gradle file

      ```
      apply plugin: 'androidx.navigation.safeargs'
      ```  
* safe arguments plugin generates nav direction classes to represent navigation from all our actions
   * We can add arguments in the navigation editor
   * arguments must be added to the nav direction if specified

      ```
      GameFragmentDirections.actionGameFragmentToGameWonFragment(numQuestions, numCorrect)
      ```