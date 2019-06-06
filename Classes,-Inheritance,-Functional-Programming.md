## Classes and inheritance

- Classes are syntactic sugar on top of the prototype-based programming model

### Recommended resources:

- https://tylermcginnis.com/beginners-guide-to-javascript-prototype/
- https://tylermcginnis.com/javascript-inheritance-vs-composition/

## Functional programming

### Concepts of functional programming

- Pure functions  
  `const timesTwo = (a) => a*2`
- Recursion

```javascript
function factorial(n) {
  if (n === 1) {
    return 1;
  }
  return n * factorial(n - 1);
}
```

- Referential transparency
- Functions are First-Class and can be Higher-Order
- Variables are Immutable

### Recommended resources:

- https://egghead.io/courses/just-enough-functional-programming-in-javascript
