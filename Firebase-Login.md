* allowing users to create an identity in their app
* we will be using Firebase Authentication library and FirebaseUI
* Setting up Firebase
   * In firebase console, create a project
   * add the Android package name => located in `build.gradle` for project
   * add SHA-1 debug signing certificate (required for Google sign-in)
   * download `google-services.json` file and place in the app directory
   * add dependency for firebase-ui-auth

      ```
      implementation 'com.firebaseui:firebase-ui-auth:5.0.0'
      ```
* Setting up Authentication methods
   * there are many different ways to allow users to login
   * we do not want to provide too many options
   * we will set up Google sign-in and email/password combination
   * these will be configured in the firebase console under authentication
 
