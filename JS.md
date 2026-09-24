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