* React Navigation

# Installation
* install package as follows:

   `yarn add @react-navigation/native`

* install and configure dependencies used by most navigators:

   `yarn add react-native-screens react-native-safe-area-context`

* react-native-screens package requires an additional step to work properly on Android
* Edit `MainActivity.java` file which is located in `android/app/src/main/java/<your package name>/MainActivity.java`. Add the following to the body of the `MainActivity` class:

   ```
   @Override
   protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(null);
   }
   ```
* add import statement to the top of this file:

   `import android.os.Bundle;`

* Wrap the entire app in `NavigationContainer`

   ```
   import * as React from 'react';
   import { NavigationContainer } from '@react-navigation/native';

   export default function App() {
      return(
         <NavigationContainer>{/* Rest of your app code */}</NavigationContainer>
      )    
   }
   ```