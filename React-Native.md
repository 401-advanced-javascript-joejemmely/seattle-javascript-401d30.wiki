React Native lets you build mobile apps using only JavaScript. It uses the same design as React, letting you compose a rich mobile UI using declarative components.

## Hello World

```javascript
import React, { Component } from 'react';
import { Text, View } from 'react-native';

export default class HelloWorldApp extends Component {
  render() {
    return (
      <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
        <Text>Hello, world!</Text>
      </View>
    );
  }
}
```

## Dev env

### Expo

Lets you test an app on a real device without having to pay for an Apple Developer Account.

### Xcode

Build the app for iOS from the react native code

### Android Studio

Build the app for Android the react native code
