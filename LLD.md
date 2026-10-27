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

= data hiding + controlled access; is achieved by access modifiers(pvt, protected, public) and getters/setters(provide controlled access to the pvt/hidden data); eg. card number is masked as it is received and this masked card no is stored in the program. what if we need real card no for refund ops? in real world, refund,etc are dealt by a payment/txn id forwarded to the resp payment gateway which takes action

# abstraction

hiding complex internal implementn details and exposg only relevant, high lvl f(n)ality to outside world; implemented thru interfaces(eg. interface defines string as the default ds for exporting data like csv, json, xml), well designed api(which offers specific endpoints and dont expose the complexity behind), abstract classes: are similar to interfaces i.e provide blueprint but contain both abstract methods(each subclass has to implement as per config) and concrete methods(subclasses inherit them w/o defining or initializing) thus making them share behavior; 

# inheritance

allows child class to inherit properties and behaviors of parent class and adds new behavior/sometimes override them for providing different implementation thus enabling code reuse