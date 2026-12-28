# Middleware

as a concept: is a function or a piece of software that sits between two components and acts as an intermediary to process, modify, validate, or handle data before passing it to the next component; 

in express, middleware is a f(n) which has access to 3 things: req, res, next(function that passes control to the next middleware in the request-response cycle); industries generally have multiple middleware f(n)s before the req reaches the route handler. eg. logger, authenticn, authorizn; express supports diff types of middleware: 
1) applcn level: bounds to instance of app() object. can run both globally on every req(like a logger) or on a req hitting a specific endpt;
2) router level: similar to applcn except it is bound to an instance of express.router thus ideal for isolating logic
3) 3rd party: add extra functionality. eg. cors(Enables Cross-Origin Resource Sharing), morgan(Logs HTTP requests in the console), cookie-parser(parses cookie headers and populates req.cookies)
4) built-in: eg. express.json(parses incoming requests with JSON payloads), 
5) error handling: defined just like regular middleware, except it always takes four arguments instead of three: (err, req, res, next); express requires all four parameters in the function signature to recognize it as an error handler

why sequence of mounting middleware matters? express executes middleware in the same order in which they are registered. order matters because later middleware depends on what earlier middleware has done. eg. json parser must run b4 route handler. if it isnt then incoming JSON request bodies will not be parsed before the route handlers execute, resulting in req.body being undefined(since json arrives in our program as a raw, flat string of text rather than a live data structure); similarly authentication middleware must be registered b4 protected routes. if not then req matches the route, res is sent and middleware is never executed. thus basic rule- if middleware A performs some ops that middleware B is dpdt on then A should be registered b4 B; 

why error-handling middleware generally registered last? when next(err) is called, Express stops executing the remaining normal middleware in the current middleware chain and looks for the next registered error-handling middleware(identified by 4 param signature). if it isnt then error may reach Express's default error handler instead since cant move up in the middleware chain

normal requests are not treated as errors in express and generally follow the chain of middlewares to reach the notfound middleware to push a 404 error for invalid routes