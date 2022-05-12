* Adding a button to the header
   * define a button using `headerLeft` or `headerRight` prop
   * note: this variable in options does not point to the screen instance

* Interacting with the screen component
   * use navigation.setOptions to get access screen's props, state, context
   
   ```
   function StackScreen() {
     return (
        <Stack.Navigator>
           <Stack.Screen
              name="Home"
              component={HomeScreen}
              options={({ navigation, route }) => ({
                 headerTitle: props => <LogoTitle {...props} />,
              })}
           />
        </Stack.Navigator>
     );
  }

  function HomeScreen({ navigation }) {
     const [count, setCount] = React.useState(0);

     React.useLayoutEffect(() => {
        navigation.setOptions({
           headerRight: () => (
              <Button onPress={() => setCount(c => c + 1)} title="Update count" />
           ),
        });
     }, [navigation]);

     return <Text>Count: {count}</Text>;
  }
  ```

* customizing back button using `headerBackTitle` and `headerBackTitleStyle`
 