*[React Navigation Introduction](https://github.com/evangreer91/Dev-Notes/wiki/React-Navigation---Introduction)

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
# Installing the native stack navigator
* provides way for app to transition between screens and manage navigation history
* conceptually works similar to how browser handles navigation state

   `yarn add @react-navigation/native-stack`

* `creatNativeStackNavigator` is a function that returns an object containing: `Screen` and `Navigator`. `Navigator` contains `Screen` elements to define the configuration for routes.

   ```
   import * as React from 'react';
   import { View, Text } from 'react-native';
   import { NavigationContainer } from '@react-navigation/native';
   import { createNativeStackNavigator } from '@react-navigation/native-stack';

   function HomeScreen() {
      return (
         <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
            <Text>Home Screen</Text>
         </View>
      )
   }

   const Stack = createNativeStackNavigator();

   function App() {
      <NavigationContainer>
         <Stack.Navigator>
            <Stack.Screen name="Home" component={HomeScreen} />
         </Stack.Navigator>
      </NavigationContainer>
   }
   ```
* `NavigationContainer` contains the navigation state
* only required configuration is `name` and `component`
* each screen can specify some options such as the title to render in the header

   ```
   <Stack.Screen 
      name="Home"
      component={HomeScreen}
      options={{ title: 'Overview' }}
   />
   ```
* to specify the same options for all screens, pass `screenOptions` prop to navigator
* to pass additional props to a screen
   * use React context to wrap the navigator with a context provider to pass data to the screens
   * Use a render callback for the screen instead of specifying a component prop

      ```
      <Stack.Screen name="Home">
         {props => <HomeScreen {...props} extraData={someData} />}
      </Stack.Screen>
      ```