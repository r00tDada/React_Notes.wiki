1. Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class.
2. Hooks don’t work inside classes — they let you use React without classes.

## Note :

1. setState actions are asynchronous and are batched for performance gains. This is explained in the documentation of setState.
setState() does not immediately mutate this.state but creates a pending state transition. Accessing this.state after calling this method can potentially return the existing value. There is no guarantee of synchronous operation of calls to setState and calls may be batched for performance gains.

2. Why would they make setState async as JS is a single threaded language  and this setState is not a WebAPI or server call?
This is because setState alters the state and causes rerendering. This can be an expensive operation and making it synchronous might leave the browser unresponsive.
Thus the setState calls are asynchronous as well as batched for better UI experience and performance.

### Rules for Hooks

1. **Only call hooks at top level**
2. **Don't call hooks inside loops,conditions or nested functions**
3. **Only call hooks from React Functions**
4. **Call them from within React Functional Components and not just any regular javascript functions**

# useState
## 3. use State with previous state

```
    const [count,setState] = useState(0)
    setState(prevCount => prevCount+1
```

## 4. use State with object

1. State variable can be anything : string, number, bolean, array, object.
2. However, unlike this.setState in a class, **updating a state variable always replaces it instead of merging it.**

```
function HookCounterThree() {
  const [name, setName] = useState({ firstname: "", lastname: "" });
  return (
    <form>
      <input
        type="text"
        value={name.firstname}
        onChange={(e) => setName({ ...name, firstname: e.target.value })}
      ></input>
      <input
        type="text"
        value={name.lastname}
        onChange={(e) => setName({ ...name, lastname: e.target.value })}
      ></input>
      <h2>First Name : {name.firstname} </h2>
      <h2>Last Name : {name.lastname} </h2>
      <h2>{JSON.stringify(name)}</h2>
    </form>
  );
}
```

## 5. use State with an array

```
function HookCounterFour() {
  const [items, setItems] = useState([]);

  const addItem = () => {
    setItems([
      ...items,
      {
        id: items.length,
        value: Math.floor(Math.random() * 10) + 1,
      },
    ]);
  };

  return (
    <div>
      <button onClick={addItem}>Add a number</button>
      <ul>
        {items.map((item) => (
          <li key={item.id}>{item.value}</li>
        ))}
      </ul>
    </div>
  );
}
```
### Notes :
1. The useState hook lets you add state to functional components.
2. In classes, the state is always an object.
3. With the useState hook, the state doesn't have to be an object.
4. The useState hook returns an array with 2 elements.
5. The first element is the current value of the state, and the second element is a state setter function.
6. When dealing with objects or arrays, always make sure to spread your state variable and then call the setter function.

# useEffect

1 The Effect Hook lets you perform **side effect** in **functional components**.

2. It is the close replacement for componentDidMount, componentDidUpdate and componentWillUnmount.

## 1. useEffect after render

1. When we specify useEffect we are basically requesting react to execute the function that we pass in the useEffect function as an argument, everytime the component renders. 
2. **useeffect is used inside the component as by doing this we can easily access the components state and props without having to write any additional code.**
```
  function HookCounterOne() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `You clicked ${count} times`;
  });

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Click {count} times</button>
    </div>
  );
}
```

## 2. Conditionally run effects

```
function HookCounterOne() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState("");

  useEffect(() => {
    console.log("Updating document title");
    document.title = `You clicked ${count} times`;
  }, [count]);

  return (
    <div>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
      ></input>
      <button onClick={() => setCount(count + 1)}>Click {count} times</button>
    </div>
  );
}
```

In the example above, we pass [count] as the second argument. What does this mean? If the count is 5, and then our component re-renders with count still equal to 5, React will compare [5] from the previous render and [5] from the next render. Because all items in the array are the same (5 === 5), React would skip the effect. That’s our optimization.

When we render with count updated to 6, React will compare the items in the [5] array from the previous render to items in the [6] array from the next render. This time, React will re-apply the effect because 5 !== 6. If there are multiple items in the array, React will re-run the effect even if just one of them is different.

** Note: Make sure the array includes all values from the component scope (such as props and state) that change over time and that are used by the effect.**

## 3. Run effects only once

The second param is an array of variables that the component will check to make sure changed before re-rendering. You could put whatever bits of props and state you want in here to check against.
Or, put nothing:

```
function HookMouse() {
  const [x, setX] = useState(0);
  const [y, setY] = useState(0);

  const logMousePosition = (e) => {
    // console.log("Mouse Event");
    setX(e.clientX);
    setY(e.clientY);
  };

  useEffect(() => {
    // console.log("use Effect is called");
    window.addEventListener("mousemove", logMousePosition);
  }, []);

  return (
    <div>
      Hooks X - {x} , Y - {y}
    </div>
  );
}
```

## 4. useEffect with cleanup

1. The useEffect cleanup is a function in the useEffect Hook that allows us to tidy up our code before our component unmounts. When our code runs and reruns for every render, useEffect also cleans up after itself using the cleanup function.

2. The useEffect Hook is built in a way that we can return a function inside it and this return function is where the cleanup happens. The cleanup function prevents memory leaks and removes some unnecessary and unwanted behaviors.

**Note that you don’t update the state inside the return function either.**

```
useEffect(() => {
  effect
  return () => {
      cleanup
  }
}, [input])
```

## 5. useEffect with incorrect dependency

```
function IntervalHookCounter() {
  const [count, setCount] = useState(0);

  const tick = () => {
    setCount(count + 1);
  };
  useEffect(() => {
    const interval = setInterval(tick, 1000);
    return () => {
      clearInterval(interval);
    };
  }, [count]); 
  return (
    <div>
      <h1>Hook : {count}</h1>
    </div>
  );
}

```

## 6. Fetching data with useEffect

```
function DataFetching() {
  const [post, setPost] = useState({});
  const [id, setId] = useState(1);
  const [idFromButtonClick, setIdFromButtonClick] = useState(1);
  useEffect(() => {
    axios
      .get(`https://jsonplaceholder.typicode.com/posts/${idFromButtonClick}`)
      .then((res) => {
        console.log(res);
        setPost(res.data);
      })
      .catch((err) => console.log(err));
  }, [idFromButtonClick]);

  const handleClick = () => {
    setIdFromButtonClick(id);
  };

  return (
    <div>
      <input
        type="text"
        value={id}
        onChange={(e) => setId(e.target.value)}
      ></input>
      <button type="button" onClick={handleClick}>
        Fetch Post
      </button>
      {/* <ul>
        {posts.map((post) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul> */}
      <div>{post.title}</div>
    </div>
  );
}

```
1. Post is not included in the array in the useEffect for the dependency so that the data is fetched only once.

# useContext

1. Context provide a way to pass data through the component tree without having to pass props down manually at every level.
```
import React, { useContext } from "react";
import ComponentF from "./ComponentF";
import { UserContext, ChannelContext } from "../App";

function ComponentE() {
  const user = useContext(UserContext);
  const channel = useContext(ChannelContext);
  return (
    <div>
      {user} - {channel}
      {/* <ComponentF /> */}
    </div>
  );
}

export default ComponentE;

```

# useReducer

1. useReducer is a hook which is used for state management.
2. **It is an alternative to useState**
3. Differences : useState is built using useReducer.
#### reduce vs useReducer
| reduce | useReducer |
| ----------- | ----------- |
| 1. reduce in Javascript | 1. useReducer in React |
| 2. array.reduce(reducer,initialValue) | 2. useReducer(reduce,initialState) |
| 3. singleValue = reducer(accumulator,itemValue) | 3. newState = reducer(currentState, action) |
| 4. reduce methods return the single value | 4. useReducer returns the pair of values. [newState,dispatch] |

1. Simple state and action.
```
import React, { useReducer } from "react";

const initialState = 0;
const reducer = (state, action) => {
  switch (action) {
    case "increment":
      return state + 1;
    case "decrement":
      return state - 1;
    case "reset":
      return initialState;
    default:
      return state;
  }
};

function CounterOne() {
  const [count, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <div>Count - {count}</div>
      <button onClick={() => dispatch("increment")}>Increment</button>
      <button onClick={() => dispatch("decrement")}>Decrement</button>
      <button onClick={() => dispatch("reset")}>Reset</button>
    </div>
  );
}

export default CounterOne;
```

2. Complex state and action.

```
import React, { useReducer } from "react";

const initialState = {
  firstCounter: 0,
  secondCounter: 10,
};
const reducer = (state, action) => {
  switch (action.type) {
    case "increment":
      return { ...state, firstCounter: state.firstCounter + action.value };
    case "decrement":
      return { ...state, firstCounter: state.firstCounter - action.value };
    case "increment2":
      return { ...state, secondCounter: state.secondCounter + action.value };
    case "decrement2":
      return { ...state, secondCounter: state.secondCounter - action.value };
    case "reset":
      return initialState;
    default:
      return state;
  }
};

function CounterTwo() {
  const [count, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <div>First Count - {count.firstCounter}</div>
      <div>Second Count - {count.secondCounter}</div>
      <button onClick={() => dispatch({ type: "increment", value: 1 })}>
        Increment
      </button>
      <button onClick={() => dispatch({ type: "decrement", value: 1 })}>
        Decrement
      </button>
      <button onClick={() => dispatch({ type: "increment", value: 5 })}>
        Increment 5
      </button>
      <button onClick={() => dispatch({ type: "decrement", value: 5 })}>
        Decrement 5
      </button>
      <button onClick={() => dispatch({ type: "increment2", value: 3 })}>
        Increment Counter 2
      </button>
      <button onClick={() => dispatch({ type: "decrement2", value: 2 })}>
        Decrement Counter 2
      </button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </div>
  );
}

export default CounterTwo;

```

3. Multiple useReducers
   
```
import React, { useReducer } from "react";

const initialState = 0;
const reducer = (state, action) => {
  switch (action) {
    case "increment":
      return state + 1;
    case "decrement":
      return state - 1;
    case "reset":
      return initialState;
    default:
      return state;
  }
};

function CounterThree() {
  const [count, dispatch] = useReducer(reducer, initialState);
  const [countTwo, dispatchTwo] = useReducer(reducer, initialState);

  return (
    <div>
      <div>Count - {count}</div>
      <button onClick={() => dispatch("increment")}>Increment</button>
      <button onClick={() => dispatch("decrement")}>Decrement</button>
      <button onClick={() => dispatch("reset")}>Reset</button>
      <div>Count2 - {countTwo}</div>
      <button onClick={() => dispatchTwo("increment")}>Increment</button>
      <button onClick={() => dispatchTwo("decrement")}>Decrement</button>
      <button onClick={() => dispatchTwo("reset")}>Reset</button>
    </div>
  );
}

export default CounterThree;

```
# useReducer with useContext 

1. useReducer - Local State Management.
2. Share state between components - Global State Management.

# Fetching data with useReducer

```
import React, { useReducer, useEffect } from "react";
import axios from "axios";

const inttialState = {
  loading: true,
  error: "",
  post: {},
};

const reducer = (state, action) => {
  switch (action.type) {
    case "FETCH_SUCCESS":
      return {
        loading: false,
        error: "",
        post: action.payload,
      };
    case "FETCH_ERROR":
      return {
        loading: false,
        post: {},
        error: "something went wrong",
      };
    default:
      return state;
  }
};

function DataFetchingTwo() {
  const [state, dispatch] = useReducer(reducer, inttialState);

  useEffect(() => {
    axios
      .get("https://jsonplaceholder.typicode.com/posts/1")
      .then((response) => {
        dispatch({ type: "FETCH_SUCCESS", payload: response.data });
      })
      .catch((error) => {
        dispatch({ type: "FETCH_ERROR" });
      });
  }, []);

  return (
    <div>
      {state.loading ? "loading" : state.post.title}
      {state.error ? state.error : null}
    </div>
  );
}

export default DataFetchingTwo;
```

## useReducer vs useState

|  Scenario   |    use State    |   use Reducer   |
|------------ | --------------- | --------------- |
| 1. Type of State | Number, String, Boolean |  Object or Array |
| 2. Number of State Transitions |  One or Two  | Too many |
| 3. Related State Transitions? | No | Yes |
| 4. Business Logic | No business Logic | Complex business logic | 
| 5. Local Vs Global | Local  | Global | 

# useCallback Hook

1. useCallback is the hook that will return a memoized version of the callback function that only changes if one of the dependencies has changed.
2. **It is useful when passing callbacks to optimized child components that rely on reference equality to prevent unnecessary renders.**

# useMemo Hook

1. The useMemo is a hook used in the functional component of react that returns a memoized value. 
2. The useMemo hook is used to improve performance in our React application.
3. const memoizedValue = useMemo(functionThatReturnsValue, arrayDepencies).
4. prevent re-rendering on dependencies which are not dependent.

**cached function - useCallback**

**cached result of the invoked function - useMemo**


# useRef Hook

1. The useRef Hook is a function that returns a mutable ref object whose .current property is initialized with the passed argument (initialValue). The returned object will persist for the full lifetime of the component.
2. const refContainer = useRef(initialValue);
3. There are two main uses of useRef that are explained in the following sections: 
  
**i) Accessing the DOM nodes or React elements.**

**ii) keeping a mutable variable.**

# Custom Hook

1. A custom hook is basically a Javascript function whose name starts with "use".
2. A custom hook can also called other hook if required.
3. Why ? To share logic - Alternative to HOC and render Props.