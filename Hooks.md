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

