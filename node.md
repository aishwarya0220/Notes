# What is node.js?

runtime environment(is the environment that provides everything a program needs to execute while it is running) that allows developers to execute js outside the browser and to create all kinds of server-side tools and applications(backend and api) in js; b4 node.js, java,php,etc were used for backend development

# npm commands

- npm ci vs npm i

    Essentially, npm install reads package.json to create a list of dependencies and uses package-lock.json to inform which versions of these dependencies to install. If a dependency is not in package-lock.json it will be added by npm install.

    npm ci (also known as Clean Install) is meant to be used in automated environments — such as test platforms, continuous integration, and deployment — or, any situation where you want to make sure you're doing a clean install of your dependencies.

    It installs dependencies directly from package-lock.json and uses package.json only to validate that there are no mismatched versions. If any dependencies are missing or have incompatible versions, it will throw an error.

    If dependencies in the package lock do not match those in package.json, npm ci will exit with an error, instead of updating the package lock.
    npm ci can only install entire projects at a time: individual dependencies cannot be added with this command.
    If a node_modules is already present, it will be automatically removed before npm ci begins its install.
    It will never write to package.json or any of the package-locks: installs are essentially frozen.

# event loop in node.js

since js single threaded, node.js uses event loop implemented by libUV; while v8 engine executes js code, libuv handles everything that interacts with the outside world; i/o = any operation where the CPU waits on another device (disk, network, keyboard, etc), instead of working directly in its own fast memory

- 6 phases of a node.js event loop; form repeatg cycle; each phase handles particular category of callbacks

1) timers: setTimeout(), setInterval(); delay of 1000ms doesnt guarantee execution at 1sec, busy js thread or other runtime work can delay the callback

2) pending callbacks: execute i/o callbacks that were deferred from earlier iteration; eg. econnrefused(tcp conncn error)

3) idle/prepare: internal phases used by libuv to prepare for event loop processing

4) poll: resp for processg available i/o events and their callbacks(fs, etc), decide whether to w8 for i/o or move on; if there are eligible setImmediate() callbacks, loop proceeds to next phase else waits for i/o subject to timers and other loop cndtn

5) check: executes callbacks scheduled using setImmediate()

const fs = require("node:fs");

    fs.readFile(__filename, () => {
    setTimeout(() => {
        console.log("Timeout");
    }, 0);

    setImmediate(() => {
        console.log("Immediate");
    });
    });                             // o/p = immediate  timeout

6) close callbacks: handle resource closing events(eg. socket.on('close')) thereby cleanly handling end of resource's lifecycle

- Promise and process.nextTick() are not event loop phases; instead use separate schedulg mechanisms; in commonjs env, nextTick runs first but in esm, promise runs first followed by nextTick(). 

- but if js is single threaded, how can we afford different mechanisms? Single thread can have multiple queues managed by the runtime

    console.log("A");

    process.nextTick(() => {            // placed in nextTick queue(not part of libUV; managed by node.js thus can starve the application)
    console.log("B");
    });

    Promise.resolve().then(() => {      // placed in microtask queue(managed by v8)
    console.log("C");
    });

    console.log("D");

- What is libUV?

C library that provides support for async i/o based on event loops(such as reading files, making n/w req, handle dns lookups); it implements the event loop phases; ops that cant be easily made non-blocking at OS level(like fs, dns lookups, crypto f(n)s) are offloaded by libuv to a _thread pool_(default 4 threads(configurable)); once worker thread finishes task, result is pushed to event loop; thus node js is single threaded for normal js execn but its runtime is not strictly single threaded; for n/w i/o(http req, tcp socket), libuv leverages OS's native async mechanism(eg. epoll on linux, iocp on windows)

setTimeout() vs setImmediate() vs process.nextTick() which implements first? process.nextTick() always wins first, followed by setImmediate(), and setTimeout(); however for setImmediate() and setTimeout(), either can run first, depends on the phase. however when both inside a callback, setImmediate() precedes


    function repeat() {
    process.nextTick(repeat);
    }

    repeat();

    setTimeout(() => {
    console.log("Timer fired");
    }, 0);

- in the above case, timeout may never get chance to run bcoz each nextTick schedules another nextTick callback thus leading to event loop starvation

# Non blocking I/O

i/o = ops where our app commncts with something outside the cpu. eg. read file using fs, api, db query and are generally slow; 

- blocking i/o: when i/o ops start, js execn waits till that op finishes and thread cant execute other js callbacks

- non-blocking i/o: can initiate an I/O operation and continue executing other code without waiting for that operation to complete; node later handles its returned result using callbacks, promise or await; thus async await deal with high lvl language features and code structuring whereas non blocking i/o is rather about how OS i/o calls behave. still remaing.