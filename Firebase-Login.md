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
* Setting up login flow
   * call launchSignInFlow method by the on click listener
      * create a providers array
      * call startActivityForResult method to launch the sign-in flow
         * we listen for the result of the sign process with a defined sign in request cod
   * In OnActivityResult, we can filter for when the user is signed in successfully
      * get the response from the resulting intent
      * check the result code to see what the result of the login was
          * log that the user is successfully logged in
          * handle the error if login is unsuccessful
   * We can see the new user on the firebase console under users 
