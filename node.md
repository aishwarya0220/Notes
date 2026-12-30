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

C library that provides support for async i/o based on event loops(such as reading files, making n/w req, handle dns lookups); it implements the event loop phases; ops that cant be easily made non-blocking at OS level(like fs, dns lookups, crypto f(n)s) are offloaded by libuv to a _thread pool_(default 4 threads(configurable)); once worker thread finishes task, result is pushed to event loop; thus node js is single threaded for normal js execn but its runtime is not strictly single threaded; these threads help execute js in multiple threads within the same node process(i.e same OS process); each worker has its own js execn thread/v8/ event loop/js memory; 
on the other hand, child processes allow us to run external system commands, scripts(thus can support diff languages like cpp/py), or separate Node.js instances in their own operating system processes unlike worker which which execute js within same node process. mutual communication happens thru IPC (Inter-Process Communication). has stronger crash isolation but also carries higher creation overhead; the cluster module is built on top of the child process functionality; unlike child process which is usually used to execute a separate task, cluster module is used to create multiple node/worker processes to scale a server application that can share same server port across CPU cores. overall request handling capacity can increase when you create 4 worker processes as each worker has its own event loop and can handle requests independently

for n/w i/o(http req, tcp socket), libuv leverages OS's native async mechanism(eg. epoll on linux, iocp on windows);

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

- non-blocking i/o: it is an operational model where main thread can initiate an I/O operation and continue executing other code without waiting for that operation to complete; node later handles its returned result using callbacks, promise or await; thus async await deal with high lvl language features and code structuring whereas non blocking i/o is rather about how OS i/o calls behave. still remaing.

# streams and buffers

1) buffer: is the temporary memory area used to store binary data; js handles strings and obj but node works with binary data like pdf, img, vids; buffer.length refers to bytes & not no of characters;

2) streams: way of processing data chunk by chunk instead of loading the entire data into memory at once; a normal fs.readfile reads file w/o streams thus must use fs.createReadStream; types: readable stream(used to read data. eg. http req, fs.createReadStream), writable stream(used to write data. eg. http res, fs.createWriteStream), duplex stream(can read and write. eg. tcp sockets), transform stream(transforms data while reading and writing. eg. converting text to uppercase, encryption, zlib compression); streams often work with buffers because the chunks received from a stream are buffers by default

3) piping: means connectg o/p of one stream to i/p of another stream(readStream.pipe(writeStream);); avoids loading entire file to memory again

4) backpressure: when reading and writing being performed at same time on diff files(generally), reads are faster thus data piles up in memory queue for writes which slows down the syst; backpressure is the flow ctrl mechanism where slow data consumer signals a fast data producer to pause sending data until the consumer catches up; the issue is handled automatically by .pipe() and manually by .write()

# modules

modules are reusable, idpdt blocks of code that can expose f(n)ality to other parts of application; easier to manage and debug as there is separation of concerns; imports work w/o need to type extension of importing file; they are managed by module systems:

1) commonJS: tradtnl module syst of nodejs; uses require and exports/module.exports; require() loads module sync and execn waits for it to load

    exports.add = (a, b) => a + b;                  
    module.exports.add = (a, b) => a + b;           // both work bcoz adding properties to the same obj


    exports = {                     // doesnt work bcoz exports is a local reference; works with module.exports bcoz is the actual
        add: (a, b) => a + b        // exported value; thus exports = ... doesnt change the exported value
    };

2) ESM: is rather js module system, also supported by node; export and import; file xtnsn are mandatory in esm to align with browser behavior and speed up module resolution; can omit xtnsn in esm if use a bundler(vite) or alternative runtimes(tsx) or map the file in package.json with xtnsn; cant use export default on more than 1 f(n) in a file; use file xtnsn .mjs or .cjs or specify module syst in pkg.json; static imports are part of module structure and are handled by module loader. can also do await import; also supports tree shaking(removing unused code during the build process) unlike cjs, though this is rather a bundler optimizn

can conditionally load modules:

    if (process.env.NODE_ENV === 'development') {
        const debug = require('./debug.');              // can also do with esm
    }

- node provides several built in modules like fs, http, os, crypto, url; use node: prefix to explicitly identify built in modules(can also import w/o using prefix). prefix preferred bcoz helps prevent package clashes with a 3rd party with same name; 3rd party modules installed with npm; both systems provide module caching(built-in feature where node saves a module in memory the very first time it is loaded. every subsequent time that module is imported or required, node returns the exact same cached object instead of reading and executing the file again); however esm doesnt provide a mutable cache object as in cjs. however workarounds exist to bypass;

- circular dpdcy occurs when 2 modules dpd on each other eg. A.js → imports B.js | B.js → imports A.js; can cause unexpected behavior; in cjs, module may receive partially initialized exports during a circular dependency; in esm, cyclic dependencies are supported through live bindings, but accessing an uninitialized binding can result in a ReferenceError

- How does node resolve modules? follows a step-by-step algo starting from core(builtin) modules like fs, path, etc; then checks rel8ve and absolute paths if specifier start with / or ./; if specifier with #, checks nearest parent pkg.json and resolves the alias via its(json file's) 'imports' field; if the specifier matches the "name" field of the current package's package.json, node resolves it using its own "exports" field; for bare specifiers(express,etc), node starts in the current directory's node_modules folder and walks up the directory tree (../node_modules, ../../node_modules, etc.) all the way to the file system root and doesnt check sibling node_modules folders outside the direct ancestor path

# error handling

- Types of errors: 
1) operational errors: are runtime or env failures in a working program; come from xtrnl syst, infra or user/input conditions; eg. timeouts, refused database connections, out-of-space disks, rate limits, or 503 responses from downstream services

2) programming errors: are bugs or mistakes in source code; eg. syntax errors, type errors, null/undefined dereferences, off-by-one loops, or flawed business logic

operational errors are handled at runtime through retries, fallbacks, input validation, and infrastructure monitoring; programming errors require changing the code itself, backed by testing and code reviews

error handling is best practice for error handling provided dont wrap every operation in it; used for both sync and async. however older node used callbacks; however it doesnt catch error from an unrelated asynchronous callback; a generic error class is best practice for representing diff types of errors; 

    try {
        setTimeout(() => {
            throw new Error("Something went wrong");
        }, 1000);
    } catch (error) {
        console.log("Caught");
    }

This will not catch the error because the callback executes later, outside the synchronous execution of the try block;

express introduces a centralised error handling pattern which provides centralized error-handling middleware; instead of repeating try/catch blocks and status responses in every controller, we forward errors to this global handler using next(err); error-handling middleware has 4 params(err, req, res, next) and express recognizes it based on this signature; merits: avoids duplicate code, maintains consistent API responses, makes debugging easier, keeps business logic separate from error-handling logic.

# Event emitters

supports built-in; executes listeners synchronously in their registration order and doesnt make callbacks async; prependListener() breaks this rule by adding an event listener to the very beginning of the listeners array for a specific event; by default gives a warning(not an exception) when more than 10 listeners are registered for a particular event on an emitter. does not prevent listeners from being added. can increase the max limit of listeners though not blindly recommended as leads to memory leak vulnerabilities

few edge cases:(cover with js)
1) off() in node removes only one registration at a time(most recent)
2) Node.js treats the event named 'error' specially; if emit an error without registering an error listener, Node.js throws the error and program crashes; can be gracefully handled by adding a listener for 'error' event; other event names don't have this special behavior(they do nothing if no listener found);

    const emitter = new EventEmitter();

    emitter.on('error', (err) => {
        console.log('Handled:', err.message);
    });

    emitter.emit('error', new Error('Something went wrong'));

    console.log('After error');

3) unlike js custom class, emit() in node returns bool(true if listener exists, else false). eg. console.log(emitter.emit('hello')), console.log(emitter.emit('unknown')) both return bool

4) async callbacks: EventEmitter by itself is synchronous, even if listeners are declared async; it does not wait for async listeners to finish and processes further listeners; in case the async listener throws error, the rejected Promise is not automatically forwarded to the emitter's 'error' event. It can become an unhandled Promise rejection(breaks node process); it can be handled gracefully by captureRejections property which automatically routes rejected Promises from listeners to the error-handling mechanism

# Graceful shutdown

means safely stopping a node application without abruptly terminating ongoing requests or operations; it ensures that server stops accepting new requests, existing requests are allowed to finish, db connections are closed, background jobs are completed or safely stopped and finally node process exits; node provides 'process' module to listen for operating system signals; can listen to imp signals like SIGTERM(standard POSIX signal that politely asks a Unix/Linux process to terminate, giving it time to clean up before exiting) or SIGINT(interrupt signal sent to a process. Usually comes from a user interrupting a program. eg. ctrl + C) using process.on("SIGTERM/INT", callback); callback uses server.close()(generally needs a timeout to counter situation where api req takes lot of time) to stop accepting new connections and waits for existing connections to finish before invoking its callback and a db closing line. in prodcn, must account for websockets, etc; process.exit() is generally called at the end which immediately terminates the node process whereas process.exitCode() sets the exit code but allows Node.js to finish pending operations naturally; unlike other signals, SIGKILL and SIGSTOP cannot be caught, blocked, or ignored as are enforced by the operating system and cannot be intercepted by the application; if no callback defined in process.on() then default behavior of process termination applies

# Process signals

notification sent to a running process by the operating system or another process to inform it that something has happened; can listen using process.on()/once(); generally used for graceful shutdowns; signals include SIGUSR1/2(Custom user defined signal and application behavior), SIGQUIT(usually terminates a process and writes a core dump(file containing a snapshot of a running program's memory at the exact moment it crashes or receives a fatal signal like SIGQUIT) for debugging), SIGKILL(Forces the process to terminate immediately); 

# why node over java, python, go

unified full stack language; faster developt & less boilerplate(few loc); handles simultaneous connections with low overhead(single threaded); node apps have smaller memory footprint and faster startup times than jvm thus reduce cloud infra costs; js built in native support for json helps parsing and sending data b/w db and client w/o heavy serialization layers; 

but what would a person save by implementing his entire app on a single thread? traditional multi-threaded servers cr8 new os threads(about 1mb of ram. if 10000 connections then 10gb ram) for every incoming user request; a cpu core can only do one thing at a time. when thousands of threads, context switching wastes cpu cycles; multiple threads if try accessing same data simulatenously can introduce race condition and thus synchronization issues thus requiring developers to write complex locks to make threads wait for their turn which slows the app; 

however java actually solved the 1MB thread problem recently with virtual threads, which give java the lightweight efficiency of node while keeping multi-core power; however node still preferred bcoz of 1st para merits(except lightweight); though java's runtime concurrency became lightweight, JVM itself is still heavy to boot; 

when java better? node struggles with heavy, synchronous CPU calculations (like video encoding, complex algorithms, or massive data crunching) because heavy computation blocks its single event loop; this where java surpasses node: scaling node across an 8-core server requires running 8 separate Node processes (each with its own memory footprint) whereas java runs in a single multi-threaded process that shares memory across all CPU cores, often making it more memory-efficient at large scale; 

While both Python and Go are powerhouse backend languages, each trades away different advantages that Node.js offers: nodejs = faster in terms of speed and concurrency, whereas python dominates for readability and AI/data ecosystem; go = compiles to a tiny, fast binary, boots instantly, and uses Goroutines using only ~2KB of RAM each across all CPU cores. thus go is fast, lightweight and multicore; still prefer node bcoz unified stack, json native, npm ecosystem; Go is objectively superior for high-throughput microservices, CLI tools, and CPU-heavy infrastructure however, for standard business web apps, node gets features shipped faster because single language and no type conversion overhead(json); 

- what is virtual machine: s/w engine that executes compiled intermediate code (like bytecode) and manages low-level execution tasks like memory, garbage collection(form of automatic memory management that finds and frees memory no longer used by a program), and Just-In-Time (JIT) compilation(method of translating computer code(typically bytecode or source code) into native machine code while a program is running, rather than before execution); examples include jvm, v8/spidermonkey/javascriptcore(diff engines for js dpdg on where it runs), CPython(one of the vm); since vm executes an intermediate format rather than raw source code, multiple languages can target the same vm. eg. kotlin, scala compile to jvm; go doesnt need a vm and compiles directly into native machine code. but it does need a runtime env for garbage collection, memory allocation,etc;

- what is runtime env: vm is the execn engine. runtime env wraps that engine with built in libraries and system support; thus v8 •  only understands core ECMAScript (variables, functions, objects, promises). It has no built-in way to read files, open network sockets, or access the DOM; node wraps v8 along with libuv event loop, fs, etc; 

- why not make all languages compile directly into native machine code? since that makes them faster: compiling directly to native machine code makes programs start faster and run predictably but it comes at a cost; portability(machine code compiled for a mac wont run on windows or android; languages relying on vm compile to bytecode which is then translated by vm to whatever device the user has), modern runtimes(jvm, v8) use JIT compilers which watch the code while it runs and compile the most-used parts into native machine code on the fly. since jit compiler can see real-world usage data as the program executes, it can sometimes apply aggressive optimizations that a traditional static compiler couldn't predict ahead of time; compiled machine-code program communicates straight with the operating system kernel, making it harder to restrict what files or memory it touches without external OS-level containers whereas since js,etc code runs in a managed virtual env, the vm can strictly block untrusted code from accessing local file syst or hardware; compiling takes time since req heavy computation whereas interpreted lang give instant feedback with zero build step speeding up prototyping

- why not cpp for web backend? backend is bottlenecked by network i/o, db queries rather than raw cpu computation; it has complex syntax, boilerplate, and slow compilation times; public facing servers handle unpredictable user input. in c++, manual memory management means a single mistake can cause a segmentation fault that crashes the entire server, or introduce severe security vulnerabilities; java/js/python offer plug and play libraries due to mature web ecosyst; while c++ not suitable for standard crud, it dominates specialized, compute-heavy backend infrastructure where microsecond latency or hardware efficiency saves millions of dollars. eg. hft, multiplayer game servers(gta 6), core infra(db, nginx)
