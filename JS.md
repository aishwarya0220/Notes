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

3) explicit - f(n) is forced to use a specific object as its this context; value set by using call(), apply(), bind()