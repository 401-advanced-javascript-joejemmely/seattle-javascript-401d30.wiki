Hooks are the new way to use state in functional component. The idea behind hooks comes from the multiple attempts (HOC, Render Props) to re-use and share logic between components.

```javascript
import React, { useState } from 'react';

// Array Destructuring
const [count, setCount] = useState(0);

function Counter() {
  const handleClick = () => {
    setCount(count + 1);
  };

  return (
    <>
      Clicked {count} times
      <button onClick={handleClick} />
    </>
  );
}
```

## Built-in hooks

### Basic hooks

- useState
- useEffect
- useContext

### Additional hooks

- useReducer
- useCallback
- useMemo
- useRef
- useImperativeHandle
- useLayoutEffect
- useDebugValue

## Tips for bulding custom hooks

By convention, hooks name should start with 'use' to let linters know that the function is a hook
