# What is LLD? 
- is the process of translating high-level components into working code structure; eg hld says we'll need notificn service. lld says we use interface notificn sender with different classes;

# class

are blueprints; define attributes(data/state) and methods(behavior)

# objects

are instances of classes

# enums

make the program less likely to break; enums can hold intrinsic values(and not just constant strings) by defining them in the class as static readonly xyz = new abc('wer', $3); enums are defined outside class whereas ones which hold intrinsic value are defined in class b4 constructor

# interface

loose coupling; acts as a blueprint/contract and lists down the methods that must be done; these methods are performed by other classes which can have different processing logics thus enforcing dependency injection; polymorphism; eg. final checkoutService class can depend on the interface instead of razorpay or stripe; in creating checkoutService, the gateway passed as argument is stored as a property so other methods can use it later

# encapsulation

= data hiding + controlled access; is achieved by access modifiers(pvt, protected, public) and getters/setters(provide controlled access to the pvt/hidden data); eg. card number is masked as it is received and this masked card no is stored in the program. what if we need real card no for refund ops? in real world, refund, etc are dealt by a payment/txn id forwarded to the resp payment gateway which takes action

# abstraction

hiding complex internal implementn details and exposg only relevant, high lvl f(n)ality to outside world; implemented thru interfaces(eg. interface defines string as the default ds for exporting data like csv, json, xml), well designed api(which offers specific endpoints and dont expose the complexity behind), abstract classes: are similar to interfaces i.e provide blueprint but contain both abstract methods(each subclass has to implement as per config) and concrete methods(subclasses inherit them w/o defining or initializing) thus making them share behavior

# inheritance

allows child class to inherit properties and behaviors of parent class and adds new behavior/sometimes override them for providing different implementation thus enabling code reuse; used when we have a 'is-a' rltnship. eg. car is a vehicle; when a class inherits from another class using the extends keyword, calling super() inside the subclass's constructor executes the initialization logic of the parent class, bringing in its properties and methods

- types:
1) single: one child extends one parent
2) multi-lvl: child itself becomes parent; eg. vehicle -> car -> electric car
3) hierarchical: multiple child extend same parent
4) multiple inheritance: a child class extends more than one parent; leads to diamond problem(ElectricCar extends both Vehicle and Machine. Both Vehicle and Machine have a start() method. When you call electricCar.start(), which version runs? The one from Vehicle? The one from Machine? Both?); only c++ and python such inheritance directly; 

# polymorphism

allows a single function, method, or operator to behave differently depending on the object or data type it is working with; eg. the buttons of a remote are same i.e powerOn(), upArrow() but action performed dpds on device like tv, ac; 

- forms:
1) compile-time(method overloading): happens when have multiple methods with same name in a single class but with diff param list; compiler determines which version to call based on type, order of argument and the dcsn is made b4 program runs
2) runtime(method overriding/dynamic dispatch): happens when child class overrides a method in its parent class and dcsn to call which is made at runtime based on the type of object; both interface and abstract classes enable polymorphism; 

Use an interface when the implementing classes are fundamentally different but share a capability. Email, Invoice, and Report have nothing in common structurally, but they can all send()

Use an abstract class when the implementing classes are a family with shared logic. All notifications need the same formatHeader() method, the same recipient and message fields, and the same constructor pattern. An abstract class provides all of that, plus the abstract send() that each child implements differently

# association

represents reltnshp b/w 2 classes where one obj uses, communicates or references to another obj; assctd objs are loosely coupled and can exist idpdtly of each other and thus have own lifecycle; represented by solid line(---) in uml diagrams with optional arrowhead(for directn) and multiplicity labels at each end

types: 
1) directionality: simplex or duplex reference?; unidirectional(one class holds reference to other while other has no knowledge. eg. order obj uses paymentGateway but gateway has no references to order); bidirectional(duplex; team has list developers and developer knows which team it belongs to)
2) multiplicity: defines how many instances of one class can be associated with instances of another class; one-to-one(user has exactly one profile and each profile belongs to one user); one-to-many(a project has many issues but each issue belong to one project); many-to-many(user can be member of many groups and a group can have many users)

# aggregation

models a container-container hierarchy/whole-part reltnshp where the whole contains ref to other obj and the obj can exist idpdtly(thus not tightly coupled); eg. a dept has professors. professors belong to dept but if dept is dissolved, professors continue to exist; eg. a playlist is has references to many songs but if we destroy a playlist then songs are not destroyed; represented by a hollow diamond

# composition

specialized form of asscn which represents a strong whole-part reltnshp b/w one obj(composite/whole) and other objects(its parts) where the composite owns its parts; an instance of part can belong to atmost one composite at a time; composite is respsble for lifecycle of its parts and when composite deleted, its parts are also deleted; eg. if order del8d, then the orderItems within it are also deleted; different from aggregn in that object instance cr8n is generally done by the composite thus when whole deleted, the obj instance also del8d whereas in aggregn obj creation is done externally.

# DRY

the principle states that every piece of business knowledge or logic should have a single, unambiguous, authoritative representation within a system; why repetition bad? when want to commit modificn due to change in reqmt, need to change in each rep8tn and if skip any then business rules not met; dry helps in improvg maintainablt, reduce inconsistencies, impr reusablt

- when DRY goes wrong: merging coincidental duplication(codes may look similar today but represent diff business comcepts(eg. cr8 a validate address for user shipping and merchant tax address. later business allows PO box for shipping or state code for GST compliance for merchant. thus we add messy conditional checks)), premature abstractions before patterns stabilize often leads to unnecessary dpdcies and tight coupling across boundaries; thus the rule of thumb for its implementation is 'keep things together if they change together', eg. password strength rules across frontend and backend, invoice and checkout total calculation(shopping cart ui, checkout payment, pdf invoice generator all show final payable amount. change in gst is applied to all)

extract method refractorg techq: identifying a block of code that performs a specific, self-contained task and moving it into its own separate, well-named function; eg. verifying membership, book availabl8y, max-borrow capacity

code duplication: identical or near-identical code fragments appearing in more than one place, often from copy-pasting;
knowledge duplication: same requirement,validation checks,rules or decision encoded in more than one place

# KISS

every additional class, interface, or abstraction introduces more relationships and interactions into the system. when these components are genuinely needed, the complexity may be justified. but when they don't serve a clear purpose, they make the system harder to work with. debugging also becomes more difficult because the logic is spread across multiple components. testing requires additional setup, and making a small change may involve modifying several parts of the design. by keeping the architecture simple, we reduce the number of moving parts and make the system easier to understand and maintain.

# YAGNI(You Aren't Gonna Need It)

central idea: don't implement functionality just because you think you might need it in the future.instead, focus on the requirements you have today. if a new requirement appears later, you can extend or refactor the system to support it. YAGNI discourages speculative functionality, not necessary engineering work

# Single Responsibility Principle(SRP) (S)

states that a class, module, or function should have only one reason to change: meaning it serves one specific role or "actor" (group of users or stakeholders requiring changes); focuses on separatg concerns to improve clarity and adaptability; what exactly is a "responsibility"? -> it is a reason for the class to change; used to solve god class(a class that tries to do every responsibility) issues like changing one part of code and suddenly five unrelated things break; it makes program easier to read/test, less brittle, scales better as teams can own diff parts of syst w/o stepping on each other's toes; pitfalls while applying srp include: over-splitting responsibilities, etc; how small should a responsblt be? no hard-and-fast rule. generally if need to use the word “and” or “or” to describe what the class does, it probably has more than one responsibility; 

# Open-Closed Principle (OCP) (O)

based on principle: software entities (classes, modules, functions, etc.) should be open for extension(as new reqmt arrive, should be able to add new behavior without touching existing code), but closed for modification(existing, working code should not be changed. Once it is written, tested, and working, you should not need to go back and alter it to add new features); such behavior is made possible by __abstraction__. eg. in payment syst, initially have paymentProcessor class which processes credit cards. later need to add paypal so added a if else chain which eventually grew alot. might accidentally break the existing credit card or PayPal functionality while adding the new payment method. eg. misplaced brace, a wrong variable name, a copy-paste error. this increases testing overhead, reduce readability and introduces scalability issues(adding new method becomes more error-prone). thus with abstraction, once creditcard class prepared, dont need to change it to add paypal, etc as can create another class which extends a common interface; pitfalls: premature abstraction; OCP is most beneficial in parts of your system that you anticipate will change or have variations

# Liskov substitn principle (L)

should be able to substitute a child class for its parent class anywhere in a program without breaking expected behavior or contracts; states that our class hierarchy should be designed in such a way that a child class does not violate or change the expected behavior or contract defined by its parent class. If it does, we're violating LSP and should reconsider our class hierarchy or abstraction; using instanceof to drive business logic or alter behavior, likely points towards an LSP violation; 
eg. we have a Document parent class with open(), getData() and save() methods. we create two child classes: EditableDocument: Supports opening, reading and saving, ReadOnlyDocument: Supports opening and reading, but not saving. on client's code, we add a method which takes the input doc of Document(parent) format. but upon calling save in ReadOnlyDocument() throws an error. thus child class cant be substituted with a parent class w/o breaking expected behavior in this case and thus violates LSP; 
Thus instead of forcing both classes to inherit saving functionality, we separate the capabilities using interfaces where Document defines common functionality like open() and getData(), Editable extends Document and adds save(). Now EditableDocument implements Editable, while ReadOnlyDocument implements only Document. this ensures that each class supports the behavior it promises. LSP doesnt promote interfaces, rather it says we must design our abstractions so that child classes can honor the parent's contract