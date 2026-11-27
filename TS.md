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


# Discriminated union

can combine multiple object types into a single union using the pipe operator (|), and each object type shares a common property with a unique literal value(referred as discriminant); eg. a payment system may have different property reqmt for diff methods but each will have a type property common which acts as the discriminant and thus can define all payment methods under a single type(though the functions using their types have to follow the property rules of their respective method)

    type Payment =
    | CardPayment
    | UpiPayment                // each type defined separately but a payment object can directly use :payment type
    | CashPayment;

# Narrowing / type narrowing

process of refining a variable's broader type into a more specific type within a certain block of code using runtime checks as type guards, allowing to safely perform operations specific to the refined type

why need narrowing? Suppose a variable can be either a string or a number; console.log(val.toUpperCase()) (where val is param) this gives a ts error bcoz toUpperCase exists on strings and not numbers

Imp type narrowing techq: 
1) type of narrowing: if(typeof value === 'string'){process the args accordingly}. imp distinction - typeof null returns "object" in JavaScript. rest all types return itself(incldg f(n) and undefined)
2) truthiness: dpds on truthy and falsy values; function printName(name: string | null){if(name){process}}
3) discriminated union narrowing: where the types are narrowed using a switch case along the discriminant property
other types exist but are not that imp
4) custom type guard(didnt understand)

used widely with discrimated unions for api response handling based on response.status as success or failure

what if we add another payment type in future(netbanking)? how do we ensure tnat we handle every case? if we add netbanking to the new union of payment but forget to handle the new case, ts returns error. however after entire case chain ends, must point towards a never type function that throws error

# Type assertion

in function printValue(value: string | number){console.log((value as string).toUpperCase())}, here we are forcing ts to treat arg as string. breaks if arg is number

# Generics

allow to write reusable code that works with different data types w/o losing type safety; dont always need to explicitly specify generic type as ts can automatically infer it; thus explicitly pass type if want to enforce one; can have more than one generic parameters; can be used with interfaces or class. eg. api responses,etc

    function identity<T>(value: T): T {                 // T is just a convention for type
        return value;
    }

    const num = identity<number>(10);
    const str = identity<string>("Hello");

can add constraints to generics to accept only certain types

    function printLength<T extends { length: number }>(     // this will accept only types which support a length property
        value: T                                            // here xtnds means must satisfy the reqmt and not necessarily is class inheritance
    ): number {
        return value.length;
    }

# Any v/s Unknown

both allow you to store values of any type, but the key difference is how safely we can use those values

- any: when assigned, ts stops checking that variable thus errors are pushed to runtime rather being caught by ts; useful when migrating legacy js code to ts

- unknown: can hold any value like any, but ts doesnt let perform ops on it unless its type is established; used when unsure of the received data type. catch(try..catch) clause variables are unknown by default

    let value: unknown = "hello";

    // value.toUpperCase(); // Error!               // cant even perform let a = value

    if (typeof value === "string") {
        console.log(value.toUpperCase()); // Works
    }

# Utility types

are predefined types that simplify common type transformations; they allow developers to create new types by modifying or selecting properties from existing types; 

1) partial: makes all properties of a type optional; eg. type UpdateUser = Partial<User>; where User is a type whose properties can be implemented by UpdateUser type; it is equivalent to id?: number; name?: string; use cases include patch api, partial form updates, updating db records;

2) required: makes all properties mandatory; eg. if reference type has id? : number, etc and we need to enforce all fields for a particular use case

3) readonly: makes all properties readonly. cant be reassigned after initializn; thus prevents accidental modificn; however readonly is shallow and modificn can be made to nested objects; 

4) pick: selects only specific properties from an existing type; eg. type PublicUser = Pick<User, "id" | "name">;, thus type PublicUser will now have id and name as properties; use cases include cr8g api responses that expose only selected fields(eg. dont wanna expose pass)

5) omit: removes specific properties from an existing type; eg. type CreateUser = Omit<User, "id">;, createUser will have all properties from User except id; use cases include cr8g user w/o id bcoz db generates automatically

6) record: cr8s an obj type with a specific key type and value type; use cases: role-permission mapping, lookup tables, id-to-object mapping

    type Roles = "admin" | "user" | "guest";

    type RolePermissions = Record<Roles, string[]>;

    const permissions: RolePermissions = {
    admin: ["read", "write", "delete"],
    user: ["read"],
    guest: ["read"]
    };


    interface UserProfile {
    email: string;
    isActive: boolean;
    }

    // Keys can be any string (e.g., a user ID), values must match UserProfile
    const usersById: Record<string, UserProfile> = {
    'user_101': { email: 'alice@example.com', isActive: true },
    'user_102': { email: 'bob@example.com', isActive: false },
    };

7) exclude: removes types from a union; type FinalStatus = Exclude<Status, "loading">, finalStatus includes all properties of status except loading

8) non-nullable: removes null and undefined from a type; type User = string | null | undefined;   type ValidUser = NonNullable<User> thus now validUser has only string property; 

9) returnType: extracts return type of a f(n); eg. function getUser() { return { id: 1, name: "Rahul", email: "rahul@gmail.com" }; };    type User = ReturnType<typeof getUser>; use cases include reusing function return types without manually defining them again

10) parameters: extract parameter types of a f(n) as a tuple; 

11) awaited: extracts the resolved type of a promise; eg. type User = Awaited<ReturnType<typeof getUser>>, if dont use awaited then we get: Promise<{ id: number; name: string }>


# why need request validation despite ts

Native TypeScript types do not run in production because TypeScript compiles down to plain JavaScript, completely stripping away all type annotations before the code ever executes; once code is compiled ts cant stop client from entering a string where the api expects a number; even if front and backend in ts for eg. frontend makes an HTTP request to your backend, data is serialized into JSON strings over the network. TypeScript cannot monitor the network pipe; your frontend only assumes the response matches the type you assigned it; thus ts primary purpose is to catch programming bugs and logic errors while you are writing code—before it ever reaches production; 

thus validation tools are used: zod, valibot, etc; 