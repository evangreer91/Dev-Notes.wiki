* pass params to a route as an object as a second parameter

   ```
   navigation.navigate('RouteName', { /* params go here */ })
   ```
* read the params on the screen using `route.params`
* `navigation.setParams` lets you update the params of a screen
* `initialParams` prop allows params of a screen to be initialized
  
   ```
   <Stack.Screen
      name="Details"
      component={DetailsScreen}
      initialParams={{ itemId: 42 }}
   />
   ```

