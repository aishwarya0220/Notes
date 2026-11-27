# EDA 

producer announces an event; other interested components subscribe to that event via an event broker and react; docoupling(temporal,locational,dependency), reactive
issues - eventual consistency, duplicate events(changes made but failure b4 acknowledgement), unexpected ordering(paymentRefunded b4 paymentCaptured),
complex failure handling,

# RR

direct interactn; caller needs to know who to contact and generally waits for the operation's response; high coupling; relatively easier failure handling,

# Monolithic architecture -
- builds an application as a single, unified unit with one centralized codebase (eg a single express app deals with orders, payments, inventory, etc)
They scale by duplicating the entire app; 

pros - Simple to build, fast initial development, easy end-to-end testing, and straightforward deployment for small apps

cons - represents SPOF thus risk of system-wide downtime, deployed as single large package thus any small update requires redeploying entire app, tightly coupled components that slow down large teams

# Microservices architecture -
- breaks an application into small, independent services(these can be separate nodejs processes) that communicate with each other through APIs 

pros - can scale only the service facing high demand, isolates failures thus one broken service keeps the rest services running, deployed idpdtly thus faster delivery cycles, flexible tech choice per service, strong team autonomy

cons - difficult local simulation, high operational overhead due to its high complexity, complex debugging across distributed networks

Implemented using workspaces (<-- study later, is a concept rather than a tool feature
    why do npm install express -w backend/services/service-one than cd and then npm i?,
    why do cd then 
)

Why isolated data models?

# Microservices ≠ Event driven

- can use an event bus in a single express app like - 

    eventBus.publish("OrderCreated", order);

and then internal handlers could respond - 

    eventBus.on("OrderCreated", sendConfirmationEmail);
    eventBus.on("OrderCreated", updateInventory);

and this all be happening on single node process

# Similarly microservices dont have to be event driven

# Distributed architecture configuration

- Functions of root node_modules - it separates how code runs locally during developt vs how it runs in production(distrbtd env)

Locally - optimizes deduplication & disk space - if all services use express, npm installs express once in the root nm instead of duplicating it across each folder; tools like ts or tsx are shared across services so that all services can use them seamlessly

Production - services are packaged indpdtly and containerized; it contains only its compiled code and prodcn dpdcy; no longer needs access to node_modules

However sometimes service folders also have their own service-lvl node modules. these only contain packages that cannot or should not be hoisted—usually packages with native binaries, platform-specific code, or version conflicts (like prisma). In this case npm uses a hoisting strategy wherein root nm holds 95% of dpdcy.]