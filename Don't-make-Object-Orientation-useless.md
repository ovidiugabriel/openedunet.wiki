First I must disclaim this article contents and remind you that in the fact [Nobody Agrees On What OOP Is](http://c2.com/cgi/wiki?NobodyAgreesOnWhatOoIs). You don't have to agree, this is written as a guideline for the current project.

##### When it is a good idea to use OOP?
In the following text, the words **type** and **data structure** are used with the meaning of **class**.
Generally it is a good idea to use an OOP design when:

1. you have a data structure with some properties and you need another type to use the same properties, at least some of them and add more properties to this structure - here you make use of **inheritance**
2. you have a basic default behaviour provided by base type and you need to override that behaviour and keep the same interface - of course, you need **polymorphism** here.
3. you have some classes that have **multiple instances**
4. you keep the usage of each object to a **single thread** 

##### When you probably should NOT to use OOP?

1. all your methods in a class are static and the class is used only to package these static methods
2. all your classes are singletons, you have a single instance of a class accessed from multiple places
3. -
4. all you need is code reuse and you don't need to access parent class properties or override parent behaviour
5. when you must share object state mutation between multiple threads