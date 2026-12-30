# What is JS?

programming language that enables to create dynamically updating content, control multimedia, make web pages interactive.

# JS architecture

arch consists of js engine and runtime env; engine contains call stack which manages f(n) execn, a memory heap which stores obj and dynamically allocated data; async ops are performed by apis provided by runtime; once async ops are ready, their callbacks are scheduled to their specific queues; event loop coordinates these queues with call stack thus async ops performed w/o blocking main execn thread

# Scope 
 
determines where a variable can be accessed.
types - block(if/else), function, global, module

- Global vs module 
module - enabled In HTML by: <script type="module" src="...">, In Node.js by: "type": "module" in package.json. top variables stay
local to the file only. dont attach to window. must use export/import

global - files load normally w/o export/import. var/const/let all go to global scope but ONLY var attaches to window object(window.x)
issues followed are namespace pollution, accidental variable overrides thus module scope more preferred

- Lexical scope - means that var's a66blt determined strictly by its physical placement of f(n) and blocks in the code.

- Lexical envmt - lexical environment is an internal data structure used by the engine to manage variable scope and determine where variables and functions are accessible in your code

- Scope chain - mechanism where if code references a var, js starts looking for it from current scope and moves outward thru parent 
scopes until finds it. if not even in global scope => referenceError

# Closure 

closure is the combination of a function bundled together with references to its surrounding state, known as the lexical environment

a closure is created when a function retains access to variables from its outer scope, even after that scope has finished executing. In JavaScript, while all functions have access to their lexical scope, a closure specifically refers to this ability when the outer scope would otherwise be inaccessible.

                    function makeCounter() {
                    let count = 0; // Local variable inside makeCounter

                    return function() { 
                        count++; // Accesses and modifies the outer variable
                        return count;
                    };
                    }

                    // counter is now the inner function returned by makeCounter
                    const counter = makeCounter(); 

                    console.log(counter()); // Output: 1
                    console.log(counter()); // Output: 2
                    console.log(counter()); // Output: 3

Normally, when a function finishes running, all of its local variables are destroyed. However, because counter holds a closure over
the environment created by makeCounter, the count variable is preserved in memory and can still be accessed and modified.

Concepts behind closure - lexical scoping, scope chain, live binding - Closures don't just capture a frozen snapshot of variables; they link to the live variables themselves. If the outer variable changes, the inner function sees the updated value

a closure is still created even if you don't store the returned function in a variable. but it becomes short-lived. It is created, executed immediately, and then quickly swept away by JavaScript's Garbage Collector

The variable counter holds a reference to the inner function.The inner function holds a hidden reference to its parent's lexical scope (the closure).Because the inner function is now safely anchored to your variable counter, JavaScript is forbidden from garbage collecting the parent scope's variables (like count)

so a returned function is said to have a closure over count when it keeps a live link to a count variable from its parent function, allowing it to read or change that variable even after the parent function has finished running

Why use them - provide encapsulation - 

        function createBankAccount(balance) {
        return {
            deposit(amount) {
            balance += amount;
            },

            getBalance() {
            return balance;
            }
        };
        }

        const account = createBankAccount(100);

        account.deposit(50);

        console.log(account.getBalance()); // 150
        console.log(account.balance);     // undefined

# Hoisting

behavior where JavaScript's execution setup(its executn env. thus declarations arent literally moved) makes certain declarations available before execution reaches their textual position.

# fetch vs axios

Key Differences
- Dependencies:

fetch: Built-in. Zero extra npm install required.

axios: Requires npm install axios.

- JSON Parsing:

fetch: You have to manually parse the response body (e.g., const data = await response.json()).

axios: Automatically parses JSON responses for you.

- Error Handling (Crucial Difference):

fetch: Only throws an error if there is a true network failure (like the server being completely dead). If the Payment Service returns a 400 Bad Request or 500 Server Error, fetch considers that a "successful" network response, so you have to manually check if (!response.ok) to trigger your catch block.

axios: Automatically treats any status code outside the 2xx range (like 4xx or 5xx) as an error and jumps straight into your catch block.

- Which one should you prefer?
Use native fetch! Since it's built into modern Node.js, it keeps your project lightweight with one fewer dependency. You just need to make sure you handle the non-2xx status codes properly.

# var vs let vs const

- declaration creates the variable container, initialization fills it with its very first value, and assignment sets a value to the variable at any point (including changing it later)

1) var = f(n) scoped thus can be accessed outside an if block considering still in the same f(n); redeclaratn and reassignment are allowed(ref code #1); its declaratn is hoisted(top of f(n)) and is assigned undefined until js hits assignment line(eg. var a = 10. var a is hoisted and a = 10 remains at the assigned line); since it is undefined(a valid state), the variable is alive from the moment the scope begins and thus no TDZ(ref code #2); 

var a = 10;
var a = 20; // Allowed
a = 30;     // Allowed

console.log(greeting); // Output: undefined (No crash!)
var greeting = "Hello World";
console.log(greeting); // Output: "Hello World"

2) let = block scoped(anything enclosed in a {}. eg. if or loops). if tried to access, returns referenceError; reassignmt allowed, redeclaratn in same scope not allowed; hoisting dimensions same for let and const: hoisted to top of the respective block but not initialized to undefined. rather enter TDZ(period from entering the scope till let or const has been initialized). considered dead zone bcoz any attempt to read or write to it will crash your program with a ReferenceError

let b = 10;
// let b = 20; // SyntaxError
b = 30;       // Allowed

3) const = block scoped; neither redclaratn nor reassignmt in same scope are allowed; cant declare w/o initial value; const prevents reassignment of the variable binding, not mutation of the object it references; can modify an object's properties or mutate an array declared with const(ref code #2), can prevent mutations in them with objects.freeze()

const c = 10;
// const c = 20; // SyntaxError
// c = 30;       // TypeError

const user = {
  name: "Rahul"
};

user.name = "Amit"; // Valid
console.log(user.name); // "Amit"

user = {}; // TypeError

- var and let unique behaviors

for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);                    returns 3,3,3
}

this happens bcoz var is f(n) scoped and js cr8s only one single block of memory; setTimeout pushes the console.log(i) callbacks into the event queue to run after 1000 ms; meanwhile loop runs synchronously and finishes instantly; by the time 1000ms timer finishes, loop already finished and i has been incremented to 3; since single memory block, all callbacks point to 3; however for let it is different

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);                    returns 1,2,3
}

since let is block scoped, js carves out brand new memory blocks for each iteration; thanks to closure, i belonging to the specific loop is captured; thus even tho callbacks still run after the loop finishes, each callback holds a reference to its own separate version of i

- b4 es6, Immediately Invoked Function Expression (IIFE) was used to solve this behavior; iife is a f(n) that runs as soon as it is defined; iife receives i as a parameter named currentValue it acts as a new local variable within the f(n)'s scope

for (var i = 0; i < 3; i++) {
  (function(currentValue) {
    setTimeout(() => console.log(currentValue), 1000);
  })(i);
}


# this. keyword

- this = refers to the object that a f(n) is assctd with or the context in which a f(n) is called. (btw console.log is also considered a f(n)); allows us to reuse f(n)s in diff execn contexts. eg. f(n) once defined can be invoked for diff objects using this keyword

4 rules: 

1) global object binding: if f(n) called w/o an object, default binding applies; 

function show() {           // Output in a non-strict browser script: window
  console.log(this);        // Output in strict mode or an ES module: undefined
}

show();

2) implicit - occurs when f(n) is invoked as a method on an obj. this keyword is set to the object which is calling the f(n)(left of the dot rule); if nested loops, this references to the immediate object in the chain 

const company = {
  brand: "TechCorp",
  employee: {
    brand: "DevStudio",
    showBrand() {
      console.log(this.brand);
    }
  }
};

company.employee.showBrand(); // Output: DevStudio (because 'employee' is left of the dot)

3) explicit - f(n) is forced to use a specific object as its this context instead of js decidg it; value set by using call(), apply(), bind()

both call and apply method invoke the f(n) immdtly however primary difference is how they pass arguments; call() requires param to be listed explicitly with ''and ,; apply() handles arguments by passing them together as an array

function introduce(hobby, city) {
  console.log(`Hello, my name is ${this.name}. I love ${hobby} and live in ${city}.`);
}

const user = { name: "Alice" };

// Immediately calls the function with 'this' set to 'user'
introduce.call(user, "hiking", "Seattle");  // Output: Hello, my name is Alice. I love hiking and live in Seattle.


// Immediately calls the function, but accepts arguments in an array
introduce.apply(user, ["hiking", "Seattle"]);   // Output: Hello, my name is Alice. I love hiking and live in Seattle.

bind() doesnt invoke f(n) immdtly. cr8s and stores a copy of the f(n) with this keyword tied to the object we specify


const boundIntroduce = introduce.bind(user);    // Returns a brand new function with 'this' permanently bound to 'user'

// You can call it later
boundIntroduce("hiking", "Seattle");   // Output: Hello, my name is Alice. I love hiking and live in Seattle.

- constructor function is a regular function used as a blueprint to create and initialize multiple objects with the same structure (properties and behaviors)

4) new binding - when call f(n) with new, js treats the f(n) as a constructor f(n) and executes steps like: create empty js object, the this keyword inside the constructor f(n) is permanently bound to the newly created object along with other internal prototype properties

function User(name) {
  this.name = name; // 'this' points to the newly created, isolated object
  console.log(this); 
}

const user1 = new User("Alice"); 
// Output: User { name: "Alice" }
// user1 now safely holds the object where `this.name` was assigned.

- bcoz this is dynamic and changes as to how a f(n) is executed in js, js has a rule hierarchy to resolve conflicts when multiple rules apply simultaneously: new binding > explicit binding > implicit binding > default binding; 

function User(name) {
  this.name = name;
}

const permanentAlex = User.bind({ name: "Fake Alex" }); 
// Explicit Binding: We are trying to force 'this' to always be { name: "Fake Alex" }

const user = new permanentAlex("Real Alex");
// New Binding: We call it with 'new' anyway!

console.log(user.name); // Output: "Real Alex"


- Arrow f(n) and this keyword: when you see an arrow function, throw the 4 precedence rules out the window. just look at where the function was typed in the codebase; doesnt have its own this binding and rather inherits this from surrounding(enclosing) scope where the f(n) was physically defined; also applicable for other concepts like event emitters of nodejs;

const user = {
  name: "Alex",
  // Regular Function
  greetRegular: function() {
    console.log(`Hello, ${this.name}`); 
  },
  // Arrow Function
  greetArrow: () => {
    console.log(`Hello, ${this.name}`); 
  }
};

user.greetRegular(); // Output: "Hello, Alex" (this points to user)
user.greetArrow();   // Output: "Hello, undefined" (this looks outward to global/window scope)


const counter = {
  count: 0,
  start() {
   
    setTimeout(() => {             // An arrow function inherits `this` from the start() method context
      this.count++;
      console.log(this.count); 
    }, 1000);
  }
};

counter.start(); // Output after 1 second: 1


# Prototype

- prototype is an object which other objects can use to get properties and methods; need em to reuse properties and methods without duplication; 

const person = {
  greet: function () {
    console.log("Hello!");
  }
};

const student = {
  name: "Rahul"
};

Object.setPrototypeOf(student, person);       

student.greet(); // Hello!          // person has method called greet; student doesnt have it but still can use bcoz person is a prototype thus 
                                    // person acts as parent and student as a child

- js has several built in prototypes. eg. access push() through array.prototype; when access a property or method, js follows a prototype chain: first checks the object itself(eg. student here), then checks object's prototype(person), continues up the chain(eg. checks array.prototype/object.prototype), if found nothing returns undefined(check below code). each check is called prototype lookup and the sequence is prototype chain

const animal = {
  eat() {
    console.log("Eating...");
  }
};

const dog = Object.create(animal);

dog.bark = function () {
  console.log("Woof!");
};

dog.bark();           // found in the object itself
dog.eat();            // found from object linked as dog's prototype
dog.toString();       // found in object.prototype

functions created using normal function declarations have a .prototype property by default, which is used when creating objects with new. Ordinary objects like animal don't have this property automatically

- prototype vs __proto__ - are distinct ways of interacting with object's prototype chain; 

prototype refers to the special object attached to constructor f(n)s(thus available only on f(n) and classes) and acts as blueprint for future inheritances; __proto__ refers to an accessor property found on object instances(thus applicable to array,f(n),object literals)

function Dog(name) {
  this.name = name;
}

// 1. Add a shared method to the constructor's blueprint
Dog.prototype.bark = function() {
  return "Woof!";
};

// 2. Create an instance
const myDog = new Dog("Rover");

// 3. The link in action
console.log(myDog.__proto__ === Dog.prototype); // true
console.log(myDog.bark()); // "Woof!" (Inherited via the chain)

_proto_ is discouraged due to deprecation and thus modern practices recommend:
• To read a prototype: Use Object.getPrototypeOf(obj)
• To write a prototype: Use Object.setPrototypeOf(obj, newProto)


# Equality and type coercion

== is loose equality; may convert(type coercion(given below)) one or both operands before comparing them; js reads text from left to right thus conversion is usually performed in that manner; 

  5 == "5";    // true
  true == 1;   // true
  false == 0;  // true

  [] == false;      // true

whereas === is strict equality; operands must have same type and value; however for non primitive data types(even if have same elements), returns false bcoz it checks whether both variables point to exact same location in memory

  const a = { x: 1 };
  const b = { x: 1 };
  const c = a;

  console.log(a === b); // false
  console.log(a === c); // true

  true === 1; // false

- Type coercion - js's process of converting a value from one type to another; two types - implicit: automatic conversion; explicit: manually converted using f(n)s like Number(), String(), Boolean()

  // Implicit
  console.log("5" + 2); // "52"
  console.log("5" - 2); // 3

  console.log(1 + 2);       // 3
  console.log("1" + 2);     // "12"
  console.log(1 + "2" + 3); // "123"
  console.log(1 + 2 + "3"); // "33"

  console.log([] + []); // ""
  console.log([] + {}); // "[object Object]"
  console.log({} + []); // Context-dependent in some script positions
  console.log(({}) + []); // "[object Object]"

  // Explicit
  console.log(Number("5") + 2); // 7
  console.log(String(5));        // "5"
  console.log(Boolean(0));       // false

- Rules for == : 
same type are compared directly;

  console.log(10 == 10);       // true
  console.log("hi" == "hi");   // true
  console.log(true == false); // false

in string and number, string is converted to a no; 

  console.log("10" == 10);   // true
  console.log("10" === 10);  // false

  console.log(Number("") == 0);      // true
  console.log("  " == 0);    // true
  console.log("abc" == 0);   // false

in boolean comparison with other data types, boolean is converted to a number first

  console.log(true == 1);     // true
  console.log(false == 0);    // true
  console.log(true == "1");   // true
  console.log(false == "");   // true

null and undefined are imp exception cases

  console.log(null == undefined);  // true
  console.log(null === undefined); // false

  console.log(null == 0);  // false
  console.log(undefined == 0); // false

  console.log(null > 0);  // false
  console.log(null == 0); // false
  console.log(null >= 0); // true

when object compared with primitive, object converted to primitive first

  console.log([] == 0);       // true
  console.log([] == "");      // true
  console.log([1] == 1);      // true
  console.log([1, 2] == "1,2"); // true
  console.log({} == "[object Object]"); // false

  String([]);       // ""
  String([1]);      // "1"
  String([1, 2]);   // "1,2"


- Truthy and falsy values

following are common falsy values;

  Value   Boolean conversion
  false     false 
  0         false 
  -0        false 
  0n        false 
  ""        false 
  null      false 
  undefined false 
  NaN       false

almost everything else is true incldg empty array and objects

  console.log(Boolean([]));     // true
  console.log(Boolean({}));     // true
  console.log(Boolean("0"));    // true
  console.log(Boolean("false"));// true
  console.log(Boolean(" "));    // true

- NaN <- special case

console.log(typeof NaN); // "number"

  console.log(NaN === NaN); // false
  console.log(NaN == NaN);  // false
  console.log(NaN > 0);     // false
  console.log(NaN < 0);     // false

  console.log(Number.isNaN(NaN)); // true
  console.log(Number.isNaN("abc")); // false


- Object.is() is a static js method that determines whether two values are the exact same value. It returns a boolean (true or false) and behaves almost identically to the strict equality operator (===), but with two key differences regarding NaN and signed zeros (+0 / -0)

  Object.is(NaN, NaN)   true          Special NaN handling
  0 === -0              true          Strict equality treats them as equal 
  Object.is(0, -0)      false         Distinguishes positive and negative zero


# Shallow and deep copy

1) shallow copy - copies only the top lvl properties; same memory references is still shared by original and copy for nested objects and arrays

  const original = {
    name: "Amit",
    address: {
      city: "Mumbai"
    }
  };

  const copy = { ...original }; // Shallow copy

  copy.name = "Rahul";
  copy.address.city = "Pune";

  console.log(original.name);         // "Amit"
  console.log(original.address.city); // "Pune"         // bcoz is a nested object

common ways to create shallow copy: 

  const copy1 = { ...original };            // Object spread
  const copy2 = Object.assign({}, original); // Object.assign
  const copy3 = [...originalArray];          // Array spread
  const copy4 = originalArray.slice();       // Array slice

however reassignments bring in differences

  const a = { nested: { x: 1 } };
  const b = { ...a };

  // Reassignment
  b.nested = { x: 2 };
  console.log(a.nested.x); // 1

  // Nested mutation
  b.nested.x = 3;
  console.log(a.nested.x);  // 1 (still 1 after the reassignment above)  // initially both obj shared same nested object but 
                            // b.nested = { x: 2 } replaced the reference in b with a new obj

2) deep copy - recursively duplicates every lvl of the object thus creating entirely indpdt duplicate tree in memory ensurg mutations to new obj never impacts the og; 

  const original = {
    name: "Amit",
    address: {
      city: "Mumbai"
    }
  };

  const copy = structuredClone(original);

  copy.name = "Rahul";
  copy.address.city = "Pune";

  console.log(original.name);         // "Amit"
  console.log(original.address.city); // "Mumbai"

  console.log(copy.name);             // "Rahul"
  console.log(copy.address.city);     // "Pune"

deepclone() is a modern js method, json.parse(json.stringify(object)) was used for breaking all original references however had tripwires bcoz worked only on data type supported by json std(primitives,structured data types) and drops properties set to undefined,symbol,f(n),date,map,set,bigInt

const a = { x: 1 };
const b = a;          // assigning an obj directly is not considered shallow copy; here a and b refer to the same object

b.x = 2;

console.log(a.x); // 2


# Destructuring

- syntax introduced in ES6 that allows to unpack values from arrays or properties from objects directly into distinct variables

1) array destructuring - done based on index

- const nums = [10, 20, 30];    

  const [a, b, c] = nums;       // can skip elements by [a, ,c], this skips 2nd element

  console.log(a); // 10
  console.log(b); // 20   
  console.log(c); // 30

- const [a, b, c] = [1, 2];

  console.log(a, b, c);         // 1 2 undefined


- const nums = [10];            // default value - acts as fallback mechanism that initializes a var if correspondg item in array

  const [a, b = 100] = nums;    // is undefined or missing

  console.log(a); // 10
  console.log(b); // 100


  const [x = 5] = [undefined];
  console.log(x); // 5

  const { a } = null            // typerror

  const [y = 5] = [null];       // null doesnt trigger default value
  console.log(y); // null

- const nums = [1, 2, 3, 4, 5];

  const [first, second, ...rest] = nums;        // rest syntax must be the last element in the destructurg pattern

  console.log(first);  // 1
  console.log(second); // 2
  console.log(rest);   // [3, 4, 5]

- swapping values, [a,b] = [b,a]

2) object destructurg - extracts properties by property name

  const user = {
    name: "Aman",
    age: 23,
    role: "Developer"
  };

  const { name, role } = user;            // order doesnt matter

  console.log(name); // Aman
  console.log(role); // Developer


- const user = {                      // extract name and store it in a variable
    name: "Aman",
    age: 23
  };

  const { name: userName } = user;

  console.log(userName); // Aman      // username is a local var and name is obj property; calling name would return referenceError as it isnt local var

- const user = { name: "Aman" };

  const { age } = user;

  console.log(age);                   // undefined; bcoz obj property doesnt exist


- const user = {
    name: "Aman",                     
    age: 23
  };

  const { city = "Mumbai" } = user;   // default value rule applies; even here, null doesnt trigger default value

  console.log(city); // Mumbai


- const user = {
    name: "Aman",
    age: 23,
    city: "Mumbai",
    role: "Developer"
  };

  const { name, ...others } = user;         // collects all properties that werent extracted

  console.log(name);
  // "Aman"

  console.log(others);
  // { age: 23, city: "Mumbai", role: "Developer" }

- const user = {
    name: "Aman",
    address: {
      city: "Mumbai",
      pincode: 400001
    }
  };

  const {
    address: { city }
  } = user;

  console.log(city); // Mumbai

  const {
    address,
    address: { city }
  } = user;

  console.log(address); // { city: "Mumbai", pincode: 400001 }
  console.log(city);    // "Mumbai"

  const data = {
    users: [
      { name: "Aman" },
      { name: "Priya" }
    ]
  };

  const {
    users: [, { name }]
  } = data;

  console.log(name); // Priya

- if assigning to existg var using object destrurg, () needed; however arrays are simple - let x,y; [x,y] = [10,20]; c.log(a) = 10;

  let a, b;

  ({ a, b } = { a: 10, b: 20 });

  console.log(a, b); // 10 20


- destructurg in f(n) parameters

function greet({ name = "Guest" } = {}) {         // = {} allows the function to be called without an argument; w/o it, calling greet() would throw
  console.log(`Hello, ${name}`);                  // error when destructurg the missing argument
}

greet({ name: "Aman" }); // Hello, Aman
greet({});               // Hello, Guest
greet();                 // Hello, Guest


- can use in loops. eg. for(const [u,v] of graph[node])


# Promises and Async/await

- js uses single threaded event loop to execute code. if an op takes time, rest of app may become unresponses in its wait thus async js is imp

console.log("Start");

setTimeout(() => {
  console.log("Data received");
}, 2000);

console.log("End");

o/p:
Start
End             // setTimeout schedules a callback to run later; js continues executg remaing code instead of waiting for 2000ms; this is async behavior
Data received

thus js can handle async ops w/o blocking the main thread

1) Promise - js object acting as placeholder for the eventual outcome of an async op; a settled promise is either fulfilled or rejected and its state doesnt change again

  const myPromise = new Promise((resolve, reject) => {
    let success = true;                         // Simulating a condition

    if (success) {
      resolve("The operation was successful!"); // Triggers .then()
    } else {
      reject("Something went wrong.");          // Triggers .catch()
    }
  });

  // Consuming the Promise
  myPromise
    .then((result) => {
      console.log(result);            // Output: "The operation was successful!"
    })
    .catch((error) => {
      console.error(error);           // Output if success was false: "Something went wrong."
    })
    .finally(() => {                  // runs after promise settles regardless of success or failure
      console.log("Operation completed");
    });

- Promise chaining - used to execute series of async ops sequentially; involves use of .then, catch, finally. everytime anyone of these is called, it creates and returns a brand new promise

  const initialPromise = new Promise((resolve) => {
    resolve(5); 
  });

  initialPromise
    .then((number) => {
      console.log(number); // Output: 5
      return number * 2;   // Returns 10 (automatically wrapped in a promise)
    })
    .then((number) => {
      console.log(number); // Output: 10
      return number + 3;   // Returns 13
    })
    .then((finalResult) => {
      console.log(finalResult); // Output: 13
    });


  // Simulated API functions returning promises
  function getUser(userId) {
    return new Promise((resolve) => {
      setTimeout(() => resolve({ id: userId, name: "Alice" }), 1000);
    });
  }

  function getOrders(username) {
    return new Promise((resolve) => {
      setTimeout(() => resolve(["Order #101", "Order #102"]), 1000);
    });
  }

  // Chaining the asynchronous actions
  getUser(42)
    .then((user) => {
      console.log(`User fetched: ${user.name}`);
      // Returning a completely new Promise
      return getOrders(user.name);                    // acts as i/p for the nex.next() callback
    })
    .then((orders) => {
      console.log(`Orders fetched:`, orders);
    })
    .catch((error) => {
      console.error("An error occurred somewhere in the chain:", error);
    });


  // returning a promise
  Promise.resolve(5)
    .then((num) => {
      return Promise.resolve(num * 2);          // if dont write return, first callback returns undefined
    })
    .then((num) => {
      console.log(num);                         // 10
    });


- async/await introduced in ES8, acts as a syntactic sugar built on promise and helps make async code look and read like sync code; .next() can become deeply nested if many operations to perform

  // with .then()
  function getData() {
    return fetch("https://jsonplaceholder.typicode.com/users/1")
      .then((response) => response.json())
      .then((user) => {
        console.log(user.name);
        return user;
      });
  }

  // with async/await
  async function getData() {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users/1"
    );                                                        // looks like sequential code

    const user = await response.json();

    console.log(user.name);
    return user;
  }

- async forces the f(n) to always return a promise

// A regular async function
async function greet() {
  return "Hello!"; 
}

// Calling it returns a Promise, not the string directly; thus we cant simply console.log(greet()) <- would return: Promise { 'Hello!' }
greet().then(value => console.log(value));          // "Hello!"

- await is used to pause execn of async f(n) until promise settles; it pulls the final resolved value directly out of the promise; it pauses the execn of only its surrounding async f(n) and remaing scripts can still be executed by js; 

- using a throw statement in catch block is called re-throwing an error; we re-throw an error when you want to intercept it locally to perform an action, but still want the application to handle or acknowledge the crash further up the call stack

  async function fetchUserData() {
    try {
      return await api.get('/user');
    } catch (error) {
      logErrorToTelemetry(error); // 1. Record the issue locally
      throw error;                // 2. Re-throw so the UI component knows it failed
    }
  }

- parallel promise execution helps save time; performed using promise.all() to execute multiple async ops concurrently; takes an iterable as i/p and returns a single combined promise; if even a single task fails, entire op aborts immdtly despite initial tasks may have succeeded. however Promise.all() does not cancel the other operations when one rejects and the aggregate Promise rejects, but other operations may continue running. eg. if last fetch fails but initial 2 were tasks for db write, then they keep working in bg thus promise.all() has no power to rollback; thus we can use abortController() in the catch block which allows to abort async ops(const controller = new AbortController(); catch{ controller.abort() })

async function loadData() {
  const profile = await fetchProfile();               // 1st profile is fetched then only our code moves to fetch notifications
  const notifications = await fetchNotifications();

  return { profile, notifications };
}

async function loadData() {
  const [profile, notifications] = await Promise.all([
    fetchProfile(),
    fetchNotifications()
  ]);

  return { profile, notifications };
}

Other promise methods:
Promise.allSettled([...]) Waits for every input to settle and reports each outcome 
Promise.race([...])       Settles with the first input that settles, whether fulfilled or rejected 
Promise.any([...])        Fulfills with the first fulfillment; rejects with AggregateError if all inputs reject

  function delay(ms) {
    return new Promise((resolve) => {
      setTimeout(resolve, ms);
    });
  }

  async function main() {
    console.log("Start");
    await delay(1000);
    console.log("After 1 second");
  }

  main();


# JS execn model(event loop (call stack, microtask vs macrotask))

- since js is a single threaded lang, event loop is a mechanism that coordinates the execution of synchronous JavaScript, queued callbacks, and asynchronous tasks, allowing js to handle asynchronous operations without blocking the main thread while those operations are pending; this event loop is built into its runtime env and not part of the language syntax itself

1) call stack - db that js uses to keep track of f(n) execn; follows lifo(bcz stack); 

function greet() {              
  console.log("Hello");     
}

function start() {
  greet();
}

start();

call stack changes like: start() is called and added to stack; greet() added on top of start() and is executed while start is paused; once greet finished and removed from stack then start() is removed from the stack

2) js engine - is the s/w resp for parsing and managing execn contexts(refer to te env in which js code runs. eg. global or function env)

3) host API - extrnl tools and interfaces provided by the env(host) running the code; allows js to interact with browser and device hardware

4) web api - type of host api provided by web browsers; expose f(n)alities like dom api(document.getElementById), timeout, localStorage

When code triggers web api, js engine offloads the task of api execn to browser and moves on to next loc; browser handles req outside main js thread and once finished drops the result into a __callback/task/macrotask queue__ which is later grabbed by event loop and pushed back into js when call stack is empty

console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

console.log("C");             // o/p order - A C B

5) microtask queue - stores high priority async callbacks; event loop completely drains the microtask queue before picking up even a single task from the macrotask queue; common tasks offloaded here include promise, queueMicrotask()

console.log("A");

Promise.resolve().then(() => {          // though promise already fulfilled, .then handler is scheduled as a microtask
  console.log("B");
});

console.log("C");                       // o/p = A C B

6) event loop - coordinates the execution of queued work; constantly checks if the Call Stack is empty. When it is, it first drains the entire Microtask Queue, handling things like Promises, and then picks a single Macrotask from the Callback Queue—like a setTimeout—pushing it onto the stack to run

console.log("1. Start");

setTimeout(() => {
  console.log("2. Timeout);
}, 0);

Promise.resolve().then(() => {
  console.log("3. Promise");
});

console.log("4. End");

o/p: 

1. Start
4. End
3. Promise (Microtask)
2. Timeout (Macrotask)


# error handling

try...catch is used for error handling; allows program to handle runtime errors gracefully instead of crashing unexpectedly; try block contains code that might throw an exception. if an exception occurs, js immediately stops executing the remaining statements in the try block and transfers control to the catch block; catch block receives an error object which commonly has three properties: error.name/message/stack(stack trace is a formatted string report of the active function calls leading up to the point where an error object was instantiated); finally is an optional block that executes whether an error occurs or not. use cases include closing db connections, hiding loading indicators after api req; can have a nested try catch wherein inner catch handles its error and doesnt propagate to the outer catch; usually paired async/await. w/o it, rejected promise causes an unhandled promise rejection, which can crash application or leave UI states broken; with fetch(), we must manually check response.ok bcoz fetch rejects n/w failures, policy blocks(csp, cors), aborted requests but accepts http error states(4xx or 5xx) as successful. this is bcoz response.ok is strictly true only when code is in 200-299 range; however fetch() follows automatic redirect and response.ok reflects the final destination's status.

throw statement lets us manually create and trigger custom errors, while try...catch intercepts those errors so the program doesn't crash;

# DOM

DOM is a programming interface that represents an HTML document as a tree of objects, allowing JavaScript to read and manipulate the page's structure, content, and styles

by typing html, we create a blueprint which is sent to the browser; browser parses the html to build a live dom tree; js performs crud ops on this dom tree using DOM api(getElementById, addEventListener()); these changes are made to the tree but html remains as it is; 

- DOM is broader concept and interface; refers to the set of rules and objects(like document,element) provided by the browser; DOM tree is the actual hierarchical structure created by that interface

dom element - live js object that represents a physical HTML tag on a web page within the browser's memory; common dom elements:


  document.getElementById("title");               // Select by ID

  document.querySelector(".card");                // Select the first matching CSS selector

  document.querySelectorAll(".card");             // Select all matching CSS selectors; returns nodelist of all matching elements; doesnt automatically
                                                  // update when dom changes

  document.getElementsByClassName("card");        // Select elements by class name; returns live html collections - reflects dom changes automatically

  document.getElementsByTagName("p");             // Select elements by tag name

- DOM modifications

  const heading = document.querySelector("h1");

  // Change text
  heading.textContent = "Hello";                              // textContent treats the assigned value as text

  // Change HTML content
  heading.innerHTML = "<span>Hello</span>";                   // innerhtml parses assigned value as html

  // Change CSS
  heading.style.color = "red";

  // Add/remove CSS classes
  heading.classList.add("active");
  heading.classList.remove("hidden");
  heading.classList.toggle("active");

  // Create and append an element
  const p = document.createElement("p");
  p.textContent = "New paragraph";
  document.body.appendChild(p);

  // Remove an element
  p.remove();

- DOM events - signals dispatched by browser to notify the code of some interesting changes that may affect code of execn; like click, i/p, change, submit, keydown, scroll; allow js to listen for interactions and execute code dynamically using __event listeners__; previously, inline handlers(<button onclick="handleClick()">Click</button>) were used b4 eventListeners. however not a good practice as mixes js into html markup, multiple listeners are not supported; 

  const button = document.querySelector("#btn");

  button.addEventListener("click", function (event) {
    console.log("Button clicked!");
    console.log(event);
  });

some event handler properties:

event.target                The element where the event originated 
event.currentTarget         element which is handling the current event 
event.type                  Event name, such as "click" 
event.key                   Keyboard key for keyboard events 
event.preventDefault()      Prevents the browser's default action, if cancelable 
event.stopPropagation()     Stops further propagation of the event

- event propagatn - order in which event handlers trigger as an event travels thru the dom tree; event goes thru 3 phases - 
1) trickling(capturing) - event starts from root of tree and and trickles down capturing listeners and can execute them if pass true or { capture: true } in addEventListener param; 
2) target phase - event reaches where action originated; executes listeners in the order specified; 
3) bubbling phase - after target executes its listeners, event moves upwards to root and in b/w executes executes listener attached to its ancestors(<div>/<body>); assctd with event delegation

# Event delegation

techq in js where attach a single event listener to the parent element instead of attaching separate listener to each child element; in such case, the child may be the target but parent is the currentTarget

html:
  <ul id="fruits">
    <li>Apple</li>
    <li>Banana</li>
    <li>Orange</li>
  </ul>

js:
  const fruits = document.querySelector("#fruits");

  fruits.addEventListener("click", (event) => {
    if (event.target.matches("li")) {                 // li is the parent
      console.log(event.target.textContent);
    }
  });

  what if child contains another element?  <li><span>Apple</span></li>

  if use if (event.target.matches("li")), here event.target is the span not li thus cndtn fails, thus we use closest() 

  list.addEventListener("click", (event) => {
    const item = event.target.closest("li");    // closest("li") searches the clicked element and its ancestors for the nearest matching <li>

    if (item && list.contains(item)) {
      console.log("Clicked:", item.textContent);
    }
  });

# Event emitter

design pattern that allows objects to communicate asynchronously by emitting named events that trigger registered listener functions. similar to publisher-subscriber model; code can be visualized as: One part of the application emits an event -> Other parts listen for that event -> When the event occurs, all registered listeners (callbacks) get executed; methods used are 
1) on(event, callback): Registers a callback for a particular event; means that whenever the greet event is emitted, this callback executes. eg. emitter.on("greet", () => { console.log("Hello!"); });
2) emit(event, ...args): Triggers an event and executes its registered callbacks. ...args is optional
3) off(event): removes a previously registered listener; 
4) once(event, callback): executes a callback only the first time an event is emitted; eg. if same event is emitted multiple times using diff callbacks, only the first one is triggered and others are ignored


class EventEmitter{         // since core js doesnt have a built in event emitter. THOUGH NODE.JS PROVIDES IT
  constructor(){
    this.events = {}
  }

  on(event, callback){
    if(!this.events[event]){
      this.events[event] = []
    }

    this.events[event].push(callback)
  }

  emit(event, ...args){
    if(!this.events[event]) return

    this.events[event].forEach(callback => {
      callback(...args)
    })
  }

  off(event, callback){
    if(!this.events[event]) return

    this.events[event] = this.events[event].filter(
      cb => cb !== callback
    )
  }

  once(event, callback){
    const wrapper = (...args) => {
      this.off(event, wrapper)          // removes the callback from callback arr
      callback(...args)                 // executes callback f(n)s passed as params
    }

    this.on(event, wrapper)             // is executed first and puts wrapper() on hold until event emits
  }                                     // works in such way that the callback is never passed as param so .once rule works
}

- few interesting edge cases:(cover with node)
1) Registering the same callback multiple times: both node and js allow duplicate registrations; off()
2) registering same callback with on() and once(): both execute as per their rules
3) Removing a listener during emit(): listeners registered at the beginning of an emission are called in order during that emission. removing a listener during the emission affects subsequent emissions, not the emission already in progress; similarly adding new listener during emit doesnt execute in current emission but from next; 
4) nested listeners: introduce issues like memory leaks, duplicate execution and execution order confusion. best practices include using .once() for nested listeners

in production we use the producer-subscriber model(kafka/message queues) then when is this actually used in apps? EventEmitter is primarily used for event-driven communication within a single node process. it allows different modules to communicate without having direct dependencies on each other. eg. User registered → Send welcome email, File uploaded → Start processing; whereas Kafka and RabbitMQ solve a different problem: communication between distributed services or processes. For example, within an Order Service, I might use EventEmitter to notify different modules about an order being placed. But if my Inventory Service and Notification Service are separate microservices, I would use a message broker like Kafka or RabbitMQ. EventEmitter is lightweight and doesn't require additional infrastructure, whereas message brokers provide distributed communication, persistence and other messaging capabilities.

# Garbage collection

memory mgt is performed by v8 engine; v8 automatically allocates memory when objects are created and uses Garbage Collection (GC) to clean up memory that is no longer needed; eg. memory is allocated for a variable object defined in a f(n). after f(n) finishes executg, the local variable is no longer accessible and if nothing else references the obj, it becomes eligible for garbage collection(automatic process of identifying and removing objects from memory that are no longer reachable by the application). however being eligible for garbage collection doesn't mean memory is freed immediately; v8 uses reachability concept for gc; an object is reachable if a chain of references connects it to a GC root, and unreachable (eligible for cleanup) if no such path exists; GC Roots are starting points from which V8 checks whether objects are reachable. can be global variables, currently active call stack references; heap is the unstructured memory space where objects, arrays, and functions are stored, and garbage collection is the automated process that frees up this space when those items are no longer needed; V8 uses generational garbage collection, where newly created objects are generally placed in the young generation. Objects that survive multiple collections can be promoted to the old generation.

# Memory Leak

memory leak happens when an application keeps references to objects that it no longer needs; as these obj are still reachable, the garbage collector cannot remove them thus memory usage keeps increasing over time; causes: global variables(don't cause memory leaks on their own but can enable leaks by keeping data alive longer than needed or losing track of allocated blocks); can detect memory leaks by using builtin memoryUsage node method; can be prevented by: Avoid unnecessary global variables, Remove unused event listeners, Clear timers, Be careful with closures(avoid retaining large objects); 

# Implementation from scratch

1) Debounce - technique that delays the execution of a function until a specified amount of time has passed since it was last triggered; eg. autocomplete hits api req for every word typed. thus we add a short timer for every action by the user after which api req is made. if another action made b4 timeout expires, the timer is reset back to default value again

  let timer;                      // core mechanism behind debounce - setTimeout, clearTimeout and closure(timer variable)

  function search() {             
    clearTimeout(timer);          // clears timeout of previous timer

    timer = setTimeout(() => {    // starts a new timer
      console.log("Searching...");
    }, 500);
  }

  
  function debounce(fn, delay) {  // implement this in an interview
    let timer;

    return function (...args) {
      clearTimeout(timer);

      timer = setTimeout(() => {
        fn(...args);
      }, delay);
    };
  }


  const log = debounce((value) => {
    console.log(value);
  }, 500);

  log("A"); // at 0 ms
  log("B"); // at 200 ms
  log("C"); // at 400 ms        // o/p will return only C(that too after 900ms; bcoz timer of A and B were cancelled)


  function searchAPI(query) {
    console.log("Searching API for:", query);   // templates to replicate api calls
  }

  const debouncedSearch = debounce(searchAPI, 500);


2) Throttling - performance-optimization technique that limits how many times a function or process can execute over a fixed period of time; 

  function throttle(fn, delay) {
    let lastCall = 0;

    return function (...args) {   // 
      const now = Date.now();     // 

      if (now - lastTime >= delay) {      // check if enough time has passed since the last execution
        lastCall = now;
        fn(...args);
      }
    };
  }

thus we can do 

  function handleClick() {
    console.log("Button clicked!");
  }

  const throttledClick = throttle(handleClick, 3000);


this is a _leading only throttle_ - f(n) executes immdtly upon 1st trigger and all subsequent calls are ignored until specified time delay has elapsed; its counterpart is 
- trailing only throttle: function doesnt execute immdtly, instead executes at end of waiting interval using most recent call's argument. eg. 1st call made at 0th sec and delay begins for 3sec. in this period, call 1 made at 1sec and 2 @ 2sec. after delay elapses, f(n) executes for call 2;

3) Promise.all() - results are preserved in input order(and not completion order) despite adding timeouts

- // Simulating API calls
  const fetchUser = () => new Promise(res => setTimeout(() => res({ id: 1, name: 'Alice' }), 1000));
  const fetchPosts = () => new Promise(res => setTimeout(() => res(['Post 1', 'Post 2']), 1500));
  const fetchStats = () => new Promise(res => setTimeout(() => res({ views: 450 }), 500));

  async function getDashboardData() {             // async and awit method
    try {
      console.log("Fetching all data concurrently...");
      
      // All requests run in parallel instead of waiting sequentially
      const [user, posts, stats] = await Promise.all([
        fetchUser(),
        fetchPosts(),
        fetchStats()
      ]);

      console.log("User:", user);
      console.log("Posts:", posts);
      console.log("Stats:", stats);
    } catch (error) {
      console.error("One of the requests failed:", error);
    }
  }

  getDashboardData();


- const p1 = Promise.resolve("A");        // old .then method
  const p2 = Promise.resolve("B");
  const p3 = Promise.resolve("C");

  Promise.all([p1, p2, p3])
    .then((results) => {
      console.log(results);
    });



  function myPromiseAll(promises) {         // implement promise.all without using promise.all
    return new Promise((resolve, reject) => {
      const results = new Array(promises.length);
      let completed = 0;

      if (promises.length === 0) {
        resolve([]);
        return;
      }

      promises.forEach((promise, index) => {
        Promise.resolve(promise).then(
          (value) => {
            results[index] = value;
            completed++;

            if (completed === promises.length) {
              resolve(results);
            }
          },
          reject
        );
      });
    });
  }

4) polyfill - is a piece of code (usually JavaScript) that implements a modern web feature in older browsers or environments that do not support it natively; didnt write code as low roi; just know the concept

5) currying - transforms a function that takes multiple arguments into a sequence of functions, each taking one argument at a time

