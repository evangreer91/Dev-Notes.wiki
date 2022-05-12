* Using params in title
   * if options is set to function that returns a configuration object
   * pass object containing `navigation` and `route` prop for the screen 

```
<Stack.Screen
   name="Profile"
   component={ProfileScreen}
   options={({ route }) => ({ title: route.params.name })}
/>
```
* options for the active screen can be updated using `navigation.setOptions`

```
<Button
  title="Update the title"
  onPress={() => navigation.setOptions({ title: 'Updated!' })}
/>
```
