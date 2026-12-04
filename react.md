# What is react

js library for building user interfaces; 

# React architecture

react follows a component based arch where ui is divided into reusable components; devs write UI using jsx which is transformed to js and cr8s react elements; it maintains an in-memory representn of UI and uses reconciliation algo to determine the changes when state/prop changes; uses fiber arch to organize rendering work, prioritize updates, and support concurrent rendering; rendering process has 2 phases: render phase(react calculates changes), commit phase(react applies those changes to actual dom); this arch makes ui develpt declarative, modular and efficient

# Reconciliation

is the process react uses to figure out what changed b/w two renders and determine minimum necessary updates to the dom; when component's state changes, react cr8s a virtual dom tree(lightweight JS object copy of real dom; fast to cr8) for that component and its childrens; this virtual dom is compared with previous virtual dom tree; the updates are decided by a diffing algo which works on 2 rules: if diff element types(eg. change from div to span/section), react builds a new component tree and replaces old with new; if element types remain same(div remains div and its className or text content changes) then react keeps the dom node and only updates the specific attributes and its parent renders again; however virtual DOM is not always faster than direct DOM manipulation. Its main benefit is efficient and predictable UI update management

- diffing algo issues with lists: it compares elements in lists by their positions/keys; if a new element added to 0th idx of list and remaining elements remain in same order, it may update each dom node to 1 below its prev and thus cr8 new node for the previously last element, thus inefficient algo. this is worse if list contains imp state; thus we use
- keys
    <ul>
    {users.map(user => (
        <li key={user.id}>
        {user.name}
        </li>
    ))}
    </ul>

keys help in identifying new items/updates and make sensible reconciliation dcsns; however must avoid using indexes as keys. if an element is removed, keys shift relative to data. eg if 0: Alice 1: Bob, then on removing alice, bob gets 0th key thus stable keys are preferred like a,b,some value

the reason for such a bug is a simple tradeoff of diffing algo: comparing 2 trees is expensive thus the algo relies on assumptions for a O(n) tc and one of such assumptn is that developer provides key such that elements are stable across renders; thus the algo compares new and old tree looking purely at keys thus the ambiguous behavior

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

# Prop driling and context

In a standard React application, data is passed top-down from parent to child via props. However, if a deeply nested child component needs data from a high-level ancestor, you have to pass that data through every single intermediate component—a painful problem known as prop drilling. Context solves this by acting as a "teleporter" for data; while context is the feature, the concept is implemented using context API which includes tools and components; mainly involves: createContext() – Creates a context, Provider – Provides data to child components, useContext() – Allows a component to access that data

    import { createContext, useContext, useState } from 'react';

    // 1. Create the Context
    const ThemeContext = createContext();

    export default function App() {
    const [theme, setTheme] = useState('dark');

    return (
        // 2. Provide the Context to the tree
        <ThemeContext.Provider value={theme}>
        <Navbar />
        </ThemeContext.Provider>
    );
    }

    function Navbar() {
    // Intermediate component doesn't need to pass the 'theme' prop!
    return <Button />;
    }

    function Button() {
    // 3. Consume the Context directly
    const theme = useContext(ThemeContext);
    return <button className={theme}>Click Me</button>;
    }

tradeoffs: Every time the Context value changes, all components consuming that context re-render; reduces reusability: component utilizing useContext becomes tightly coupled to that specific provider and cannot easily be used elsewhere

- Redux is a centralised state mgt library to maintain a global container for data instead of managing data locally thus avoids prop drilling; offers methods to manage the application state and address state changes; though context and redux solve same problem of prop drilling, redux is more comprehensive state mgt soln: better for high freq modifications as component with the exact piece of data is re-rendered

# Custom hooks

- these are similar to js helper f(n)s i.e a reusable f(n) with logic to perform some operation. the difference is that they can hook into react's lifecycle using useState, etc; 

    import { useState } from "react";

    function useCounter() {
    const [count, setCount] = useState(0);

    function increment() {
        setCount(prev => prev + 1);
    }

    return { count, increment };
    }


    function Counter() {
    const { count, increment } = useCounter();

    return (
        <button onClick={increment}>
        Count: {count}
        </button>
    );
    }

# Machine coding:

1) Auto-complete: 


import React, { useState } from "react";

const fruits = [
  "Apple",
  "Apricot",
  "Banana",
  "Blueberry",
  "Cherry",
  "Grapes",
  "Mango",
  "Orange",
  "Pineapple",
];

function Autocomplete() {
  const [query, setQuery] = useState("");

  const suggestions = fruits.filter((fruit) =>
    fruit.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <div>
      <input
        type="text"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search fruits..."
      />

      {query && (
        <ul>
          {suggestions.map((fruit) => (
            <li
              key={fruit}
              onClick={() => setQuery(fruit)}
            >
              {fruit}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default Autocomplete;
    

- - few improvements:

- show and hide dropdown

    const [isOpen, setIsOpen] = useState(false);

    <input
    value={query}
    onChange={(e) => {
        setQuery(e.target.value);
        setIsOpen(true);
    }}
    onFocus={() => setIsOpen(true)}
    />

    {isOpen && query && (
    <ul>
        {suggestions.map((fruit) => (
        <li
            key={fruit}
            onClick={() => {
            setQuery(fruit);
            setIsOpen(false);           // dropdown closes after selection
            }}
        >
            {fruit}
        </li>
        ))}
    </ul>
    )}

- handle no results found

    {isOpen && query && (
    <ul>
        {suggestions.length > 0 ? (
        suggestions.map((fruit) => (
            <li key={fruit} onClick={() => {
            setQuery(fruit);
            setIsOpen(false);
            }}>
            {fruit}
            </li>
        ))
        ) : (
        <li>No results found</li>
        )}
    </ul>
    )}

- click outside to close

    import { useEffect, useRef } from "react";

    const containerRef = useRef(null);

    useEffect(() => {
    function handleClickOutside(event) {
        if (
        containerRef.current &&
        !containerRef.current.contains(event.target)
        ) {
        setIsOpen(false);
        }
    }

    document.addEventListener("mousedown", handleClickOutside);

    return () => {                              // wrap in a <div ref = {containerRef}> in input and dropdown return function
        document.removeEventListener(
        "mousedown",
        handleClickOutside
        );
    };
    }, []);

- keyboard navigation:


    const [activeIndex, setActiveIndex] = useState(-1);

    function handleKeyDown(e) {
    if (!isOpen) {
        if (e.key === "ArrowDown") {
        setIsOpen(true);
        }
        return;
    }

    if (e.key === "ArrowDown") {
        e.preventDefault();
        setActiveIndex((prev) =>
        (prev + 1) % suggestions.length
        );
    }

    if (e.key === "ArrowUp") {
        e.preventDefault();
        setActiveIndex((prev) =>
        prev <= 0 ? suggestions.length - 1 : prev - 1
        );
    }

    if (e.key === "Enter" && activeIndex >= 0) {
        setQuery(suggestions[activeIndex]);
        setIsOpen(false);
        setActiveIndex(-1);
    }

    if (e.key === "Escape") {
        setIsOpen(false);
        setActiveIndex(-1);
    }
    }


<input onKeyDown={handleKeyDown} />         // logic attached using onKeyDown prop directly on input element


- debounce component


    import { useEffect, useState } from "react";

    function useDebounce(value, delay) {
        const [debouncedValue, setDebouncedValue] = useState(value);

        useEffect(() => {
            const timer = setTimeout(() => {
            setDebouncedValue(value);
            }, delay);

            return () => clearTimeout(timer);
        }, [value, delay]);

        return debouncedValue;
    }

2) Infinite scroll vs pagination

- inf scroll: technique where new data automatically loads as the user scrolls toward the bottom of a page; when user is required to click a next button after reaching bottom, this is pagination.

inf scroll is useful for content discovery applications where users continuously explore items; can be implemented by intersection observer or scroll event. Pagination is better when users need structured navigation, direct access to specific pages, or control over the results they are viewing such as transaction histories;

- issues of pagination: pogo-sticking problem(if pagination state not preserved, if user explore an opt on page 3 and clicks back they start again from page 1), small taps from touchscreen devices difficult to accurately hit 
- adv of pagination: dom trees lightweight for specific page, footer accessblt, easier wayfinding and sharing(urls include query params like ?page=3 thus ez to bookmark)

- issues of inf scroll: footer unreachable as buried by new content, if lose conncn or refresh then yanked back to the top, heavier dom bcoz unbounded growth(fix include virtualizn(dont keep every scrolled element in dom. render only items in currently visible viewport + a small buffer))
-adv of inf scroll: users are highly engaged/immersed, effective for serendipitous consumption, mobile friendly by design

alternatives include a load more button


- simulating api: 

const fetchPosts = async (page) => {
    await new Promise(resolve => 
        setTimeout(resolve, 1000)
    )

    const limit = 10
    const totalPosts = 50

    const start = (page - 1) * limit

    const posts = Array.from(
        { length: Math.min(limit, totalPosts - start) },
        (_, index) => ({
            id: start + index + 1,
            title: `Post: ${start + index + 1}`
        })
    )

    return {
        posts,
        hasMore: start + limit < totalPosts 
    }
}

- cr8g loadMore f(n)

const [posts, setPosts] = useState([]);
const [page, setPage] = useState(1);
const [loading, setLoading] = useState(false);
const [hasMore, setHasMore] = useState(true);
const [error, setError] = useState(null);

const loadMore = async () => {
    if(loading || !hasMore) return

    setLoading(true)
    setError(null)

    try {
        const data = await fetchPosts(page)

        setPosts(prev => [...prev, ...data.posts])

        setHasMore(data.hasMore)

        setPage(prev => prev+1)
    }catch{
        setError("Failed to load posts")
    }finally{
        setLoading(false)
    }
}

- Intersection observer

const observerRef = useRef(null)

const sentinelRef = useCallback(
    node => {
        if(observerRef.current) observerRef.current.disconnect()

        if(!node) return

        observerRef.current = new IntersectionObserver(
            entries => {
                if(entries[0].isIntersecting && hasMore && !isLoading){
                    loadMore()
                }
            },
            {
                root: null,
                rootMargin: "100px",
                threshold: 0
            }
        )
        observerRef.current.observe(node)
    },
    [loadMore, hasMore, isLoading]
)


- final code


    import React, {
    useState,
    useEffect,
    useRef,
    useCallback
    } from "react";

    const fetchPosts = async (page) => {
    await new Promise(resolve =>
        setTimeout(resolve, 1000)
    );

    const limit = 10;
    const totalPosts = 50;
    const start = (page - 1) * limit;

    const posts = Array.from(
        { length: Math.min(limit, totalPosts - start) },
        (_, i) => ({
        id: start + i + 1,
        title: `Post ${start + i + 1}`
        })
    );

    return {
        posts,
        hasMore: start + limit < totalPosts
    };
    };

    export default function InfiniteScroll() {
    const [posts, setPosts] = useState([]);
    const [loading, setLoading] = useState(false);
    const [hasMore, setHasMore] = useState(true);
    const [error, setError] = useState("");

    const pageRef = useRef(1);
    const loadingRef = useRef(false);
    const observerRef = useRef(null);

    const loadMore = useCallback(async () => {
        if (loadingRef.current || !hasMore) return;

        loadingRef.current = true;
        setLoading(true);
        setError("");

        try {
        const data = await fetchPosts(pageRef.current);

        setPosts(prev => [...prev, ...data.posts]);

        pageRef.current += 1;
        setHasMore(data.hasMore);
        } catch (err) {
        setError("Something went wrong!");
        } finally {
        loadingRef.current = false;
        setLoading(false);
        }
    }, [hasMore]);

    // Initial API call
    useEffect(() => {
        loadMore();
    }, [loadMore]);

    // Intersection Observer
    useEffect(() => {
        const observer = new IntersectionObserver(
        entries => {
            if (entries[0].isIntersecting) {
            loadMore();
            }
        },
        {
            root: null,
            rootMargin: "100px",
            threshold: 0
        }
        );

        observerRef.current = observer;

        const target = document.querySelector(
        "#scroll-sentinel"
        );

        if (target) observer.observe(target);

        return () => observer.disconnect();
    }, [loadMore]);

    return (
        <div>
        <h2>Infinite Posts</h2>

        {posts.map(post => (
            <div
            key={post.id}
            >
            {post.title}
            </div>
        ))}

        {error && (
            <div>
            {error}
            <button onClick={loadMore}>
                Retry
            </button>
            </div>
        )}

        {loading && <p>Loading...</p>}

        {!hasMore && (
            <p>No more posts!</p>
        )}

        <div
            id="scroll-sentinel"
            style={{ height: 20 }}
        />
        </div>
    );
    }


- scroll event                          // can fire very frequently thus may need throttling or other optimizations

    useEffect(() => {
        const handleScroll = () => {
            const {
            scrollTop,
            scrollHeight,
            clientHeight
            } = document.documentElement;

            if (
            scrollTop + clientHeight >=
            scrollHeight - 100
            ) {
            loadMore();
            }
        };

        window.addEventListener(
            "scroll",
            handleScroll
        );

        return () => {
            window.removeEventListener(
            "scroll",
            handleScroll
            );
        };
    }, [loadMore]);


3) Carousel

like a slideshow; users cycle thru multiple pieces of content(eg img) within a single space on a webpage

Functional requirements: Display one slide at a time. Automatically move to the next slide every 3 seconds. Pause auto-play when the user clicks Pause. Resume auto-play when the user clicks Play. Previous and Next buttons. Loop back to the first slide after the last slide. Show current slide indicators (dots).


    import { useState, useEffect } from "react"

    const slides = [
        {
            id: 1,
            title: "Welcome",
            description: "Learn React by building projects"
        },
        {
            id: 2,
            title: "Build",
            description: "Understand hooks and component design"
        }
    ]

    function Carousel(){
        const [currentIndex, setCurrentIndex] = useState(0)
        const [isPlaying, setIsPlaying] = useState(true)

        const totalSlides = slides.length

        const nextSlide = () => {
            setCurrentIndex((prevIndex) => 
                (prevIndex + 1) % totalSlides
            )
        }

        const prevSlide = () => {
            setCurrentIndex((prevIndex) => 
                (prevIndex - 1 + totalSlides) % totalSlides
            )
        }

        const goToSlide = (index) => {
            setCurrentIndex(index)
        }

        useEffect(() => {
            if(!isPlaying || totalSlides <= 1) return

            const timer = setInterval(() => {               // setInterval rp8dly executes after intervals whereas timeout executes once
                setCurrentIndex((prevIndex) => 
                    (prevIndex + 1) % totalSlides
                )
            }, 3000)

            return () => clearInterval(timer)

        }, [isPlaying, currentIndex, totalSlides])

        if(totalSlides === 0){
            return <p>No slldes available </p>;
        }

        const currentSlide = slides[currentIndex]

        return (
            <div className="Carousel">
                <div className="slide">
                    <h2>{currentSlide.title}</h2>
                    <p>{currentSlide.description}</p>
                </div>

                <div className="controls">
                    <button onClick={prevSlide}>
                        Previous
                    </button>

                    <button onClick={() => setIsPlaying(!isPlaying)}>
                        {isPlaying ? "Pause" : "Play"}
                    </button>

                    <button onClick={nextSlide}>
                        Next
                    </button>
                </div>

                <div className="indicators">
                    {slides.map((slide, index) => (
                        <button
                            key='slide.id'
                            className={currentIndex === index ? 'dot active' : 'dot'}
                            onClick={goToSlide}
                        />
                    ))}

                </div>
            </div>
        )
    }


4) dynamic/multi step form driven by json

it is a ui whose structure, fields, validation rules, and flow are defined and rendered from a configuration file (written in JSON) rather than being hardcoded directly into the application's HTML or component code; instead of a developer manually writing <input> tags and state handlers for every single question, a client-side or server-side rendering engine reads a JSON schema and builds the form interactively at runtime

its work is divided into several components:
- progress bar: provides visual feedback regarding user's journey thru form sequence; 

- step renderer: reads the array of steps defined in the JSON schema, figures out which step is currently active (based on form state), and renders the structural wrapper for that step. It also handles the injection of Next, Back, and Submit buttons

- field renderer: iterates through the fields array provided by the current step. It checks the type property specified in the JSON and dynamically switch-cases or maps it to the corresponding UI element

- validation: evaluates user inputs against defined business rules to ensure data integrity before allowing progression

// code remaining(skipped. dont think as relevant)