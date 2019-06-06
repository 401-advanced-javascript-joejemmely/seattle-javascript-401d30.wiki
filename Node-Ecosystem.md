## Node and NPM

**_Node_** is a JavaScript **_runtime_** based on **_V8_**. It allows JavaScript to communicate with the OS (outside of a web browser).

**_NPM_** is the package manager for **_Node_**.

## ECMAScript 2015 aka ES6

**_ES6_** is the **_6th edition_** of the **_ECMAScript language_**. It is standardized by **_Ecma International_**.

### What's new in ES6

- `let` and `const`  
  ✅`let i = 0; i++`  
  ❌ `const i = 0; i++ //const stands for constant and can't be re-asigned`

* Block scope

```javascript
{
  const name = 'Joe'; // the scope is limited to the block {...}
}
console.log(name); // undefined
```

- Classes and inheritance  
  https://tylermcginnis.com/beginners-guide-to-javascript-prototype/

- Default parameters
  `function sayMyNameSayMyName(band="Destiny's Child")`

- Destructured assignment  
  https://wesbos.com/destructuring-objects/

- Generators
- Iterators for..of
- Maps
- Promises
- Rest parameters `function sum(...theArgs) //theArgs is an array of all the parameters`
- Sets (like an array but each value is unique -> useful to remove duplicate on an array)
- Spread operator `[...string] // ['s','t','r','i','n','g']`
- Template literals `are ${'awesome'.toUpperCase()}`
