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


- Arrow f(n) and this keyword: when you see an arrow function, throw the 4 precedence rules out the window. just look at where the function was typed in the codebase; doesnt have its own this binding and rather inherits this from surrounding(enclosing) scope where the f(n) was physically defined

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