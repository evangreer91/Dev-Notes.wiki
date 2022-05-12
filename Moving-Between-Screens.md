* `navigation` prop is passed down to the screen components

* `navigation.navigate` is used to navigate to defined routes. If we navigate to a route that is not defined, nothing will happen

```
import * as React from 'react';
import { Button, View, Text } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

function HomeScreen({ navigation }) {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Text>Home Screen</Text>
      <Button
        title="Go to Details"
        onPress={() => navigation.navigate('Details')}
      />
    </View>
  );
}
```
* We can add repeated route to the navigation history using `navigation.push`

```
<Button
  title="Go to Details... again"
  onPress={() => navigation.push('Details')}
/>
```

* `navigation.goBack` allows you to programmatically go to the previous screen
* `navigation.popToTop` allows you to go back to the first screen in the stack