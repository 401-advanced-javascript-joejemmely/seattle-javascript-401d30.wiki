## Deployment

### Updates

#### Over-the-Air (OTA)

For small updates (assets, …)

! Although it may be tempting to use OTA for adding features, you can get it trouble with Apple/Google by doing so

#### App Store

For new features and significant updates

### Cost 💵

#### iOS

\$99/year

#### Android

\$25/year

## Plateform specific code

```javascript
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  // Platform.OS will be 'ios' or 'android'
  height: Platform.OS === 'ios' ? 200 : 100
});
```
