# Reconciliation

is the process react uses to figure out what changed b/w two renders and determine minimum necessary updates to the dom; when component's state changes, react cr8s a virtual dom tree(lightweight JS object copy of real dom; fast to cr8) for that component and its childrens; this virtual dom is compared with previous virtual dom tree; the updates are decided by a diffing algo which works on 2 rules: if diff element types(eg. change from div to span/section), react builds a new component tree and replaces old with new; if element types remain same(div remains div and its className or text content changes) then react keeps the dom node and only updates the specific attributes and its parent renders again

- diffing algo issues with lists: it compares elements in lists by their positions; if a new element added to 0th idx of list and remaining elements remain in same order, it may update each dom node to 1 below its prev and thus cr8 new node for the previously last element, thus inefficient algo. this is worse if list contains imp state; thus we use 
- keys
    <ul>
    {users.map(user => (
        <li key={user.id}>
        {user.name}
        </li>
    ))}
    </ul>

keys help in identifying new items/updates and make sensible reconciliation dcsns; however must avoid using indexes as keys. if an element is removed, keys shift relative to data. eg if 0: Alice 1: Bob, then on removing alice, bob gets 0th key thus stable keys are preferred like a,b,some value

- react.memo() - higher-order component (HOC) used to optimize performance by preventing unnecessary re-renders of a functional component when its parent re-renders(by default when parent component updates, all its children re-render automatically); works by wrapping child. re-renders only if its props change

# Controlled and uncontrolled components

1) Controlled component - form element whose value is ctrld by react state using props(such as value(<input value={name}>)) and event handlers(such as onChange) thus relying on react as its source of truth; adv include instant validatn of user i/p, conditional UI(disable submit btn), consistent data flow(thus ui in sync with app data)

2) Uncontrolled component - form element handled entirely by dom; instead of event handlers, we pull data directly from dom using useRef hook thus relying on DOM as its source of truth; typing into unctrld component doesnt automatically update react state rather react can set its initial value and read their current values when needed; can configure components as controlled or uncontrolled; uncontrolled are preferred bcoz less boilerplate(ctrld need useState -> bind a value prop -> attach onChange handler), avoid unnecessary re-renders or state overheads for simple interactions

    function handleSubmit() {
        alert("Name: " + nameRef.current.value);        // .current.value reads latest value when form is submitted
    }

    return (
        <div>
        <input ref={nameRef} placeholder="Enter your name" />
        <button onClick={handleSubmit}>


# Hooks

special f(n)s in react that let f(n)al components(js functions that return JSX) use react features like state, lifecycle reltd behavior and references to dom elements; b4 hooks these attributes assctd with js class components(manage state in a constructor, bind event handlers, split logic across diff lifecycle method) thus making code shorter, cleaner, and easier to reuse

    import { useState } from "react";

    function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div>
        <p>Count: {count}</p>
        <button onClick={() => setCount(count + 1)}>
            Increment
        </button>
        </div>
    );
    }

1) useState: allows to add state variables to f(n)al components and store and remember data that updates => automatically causing ui to re-render; const [state, setState] = useState(initialValue) where state = current value, setState = f(n) to request an update; thus useState triggers component re-render when value change whereas useRef persists data across renders without triggering re-render

  function increment() {
    setCount(prev => prev + 1);                 prev param instead of count as multiple count + 1 would inrement the same number once
  }

states not to be mutated directly, rather create an object: setUser(prev => ({ ...prev, name: "Rahul" })); 

- derived state: is any value that can be computed completely from existing state or props

2) useEffect: allows to perform side-effects(operations that interact with components outside the react rendering lifecycle. eg. fetching api, setting up timers, etc) in f(n)al components; syntax includes f(n) containing the side-effect logic and optional dependencies array. useeffect behavior depends on dependencies array: 
- no dpdcy: effect runs after every single render

    useEffect(() => {
    console.log("I run after every render!");
    });

- empty dpdcy(,[]): runs only once on mount
- dpdcy array with values([state]): run when value changes. eg. fetching data when userId changes

when we initialize xtrnl ops in a component, they may continue running in browser's memory even if component has unmounted thus we return a cleanup f(n) like return () => { console.log("Cleanup"); } to prevent memory leaks, state updates on unmounted components, etc; 


- Stale closure: occurs when a function captures and references outdated state or prop values from a previous render cycle instead of accessing the up-to-date data; 

    function Counter() {
    const [count, setCount] = useState(0);

    useEffect(() => {
        const id = setInterval(() => {
        setCount(count + 1);
        }, 1000);

        return () => clearInterval(id);
    }, []);

    return <h1>{count}</h1>;
    }

here, interval cr8ed by initial render with count = 0; bcoz empty dpdcy array, interval keeps capturing that value and thus every tick calls setCount(1); to fix this, use f(n)al state update(prev param), add count to dpdcy

    function Example() {
    const [count, setCount] = useState(0);

    function handleClick() {
        setTimeout(() => {
        console.log(count);
        }, 2000);
    }

    return (
        <button onClick={handleClick}>
        Log count
        </button>
    );
    }

here, despite us clicking button 5 times, f(n) returns 0 bcoz callback captures the value from the render in which we first clicked

3) useCallback: caches(memoizes) function definition between component re-renders until its dpdcy changes; why imp? eg. child receives a f(n) as a prop. in each re-render unnecessary child re-renders are triggered; 

    import { useCallback } from 'react';

    const memoizedFunction = useCallback(
    () => {
        // The code you want to run
        console.log(dependencyVar);
    },
    [dependencyVar] // The dependency array
    );

4) useMemo: caches result of an expensive calculation b/w component re-renders; eg. of xpnsv calcn include db filtering/search, math computn like cryptog hash

# React lifecycle

series of stages a component goes through from the moment it is created and inserted into the user interface to the moment it is destroyed and removed completely; 

1) mounting: component cr8ed and inserted into dom; happens only once per component instance; eg. useeffect hook with empty dpdcy array
2) updating: triggered when state/prop changes forcing ui to re-render; eg. useeffect with variables in its dpdcy array
3) unmounting: when component removed from dom entirely; happens when user navigates to new page or closes modal; eg. cleanup f(n) returned in useeffect