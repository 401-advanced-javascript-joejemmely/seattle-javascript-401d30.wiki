# Callbacks

Callback are functions that you can pass as arguments (the ref of an existing function or an anonymous function) to another function

```javascript
function callMeBack(number, cb) {
  cb(number);
}

const callWithSkype = number => `Calling ${number} with Skype`;

callMeBack(2061234567, skype);
```

# Promises

```javascript
function orderFood(typeOfFood, time) {
  return new Promise((resolve, reject) => {
    if (time < closingTime) resolve(food);
    else reject('we are closed');
  });
}

const food = orderFood('pizza')
  .then(food => `eat ${food}`)
  .catch(error => `No food because ${error}`);
```

# Async/Await

Async/await syntactic sugar for **_Promises_** therefore

```
async getFood(typeOfFood, time) {
  try {
    const food = await orderFood(typeOfFood, time);
    console.log(`eat ${food}`);
  } catch (error) {
    console.log(`No food because ${error}`)
}
```
