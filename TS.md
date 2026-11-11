# What is TS

obj oriented lang built on top of js; is a superset of js; ts code is compiled into js which can then run in browsers or node.js; helps developers build scalable and maintainable applications by catching errors during development

# TS architecture

ts compiler(tsc) takes .ts source code as i/p; scanner performs lexical analysis and converts source code into stream of tokens that parser can understand; parser takes the tokens and performs syntax analysis by checking whether the tokens follow ts grammar and then generates an abstract syntax tree(AST); binder walks thru the AST and generates symbols(it represents named entities in the program) and scopes(lexical boundary) and connects symbols with their declarations so the type checker can understand how diff parts of the codebase relate to each other; type checker uses symbols and type info to verify that program follows ts's type system; finally emitter generates js output wherein type annotations are removed(k/a as type erasure) as not supported by js; however generated js doesnt check whether a param typed to string is actually a string at runtime. still need runtime validation check if data comes from api

# what is tsconfig.json

ctrls how tsc compiles the project; target=js version to generate; module=module syst to use(commonjs/esm)

# what happens if ts compilation fails

tsc reports error; however may still emit js despite errors dpdg on compiler config. use tsc --noEmitOnError to prevent js emission on error;

# diff b/w ts and js

ts supports static type checking, oops, richer type aware ide support; js better choice if want to minimize setup overhead and move fast

# Structural typing

means that type compatibility is determined by the shape or structure of an object (its properties and methods) rather than its explicit name or declaration

# type vs interface

interfaces primarily used to define objects. cant represent tuples, primitives, etc; type is more flexible and can represent objects, unions, intersections, primitives, tuples, and more; both can extend to each other

- differences: 

interfaces can be declared multiple times with same name. ts merges them; whereas type aliases dont support declaration merging

both support extending existing definitions, but the syntax differs. 

    interface Person {
    name: string;
    }

    interface Employee extends Person {
    salary: number;
    }

    const emp: Employee = {
    name: "Rahul",
    salary: 50000
    };

- &(intersection)

    type Person = {
    name: string;
    };

    type Employee = Person & {
    salary: number;
    };


can cr8 union types('pending' | 'success')(similar to enum but each option can hold its own unique properties and data) using type; not possible with interface

both can be implemented by classes

# Union type

allows a variable to hold values of two or more different types; 

    function printId(id: number | string) {
        console.log(id);
    }

    printId(101);       // Valid            // can use an if block specifying typeof id === "string" and perform specific ops
    printId("ABC123");  // Valid            // typeof helps us achieve type narrowing

can implement union with arrays(let data: (string | number)[]. this array can contain number or strings); esp useful in making api handling type-safe and predictable

    type Success = {
        status: "success";
        data: string[];
    };

    type Failure = {
        status: "error";
        message: string;
    };

    type ApiResponse = Success | Failure;