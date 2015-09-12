First I must disclaim this article contents and remind you that in the fact [Nobody Agrees On What OOP Is](http://c2.com/cgi/wiki?NobodyAgreesOnWhatOoIs). So if you don't agree with this discussion, don't be worried. I am an heretic when it comes to programming in general, not only to OOP.

This article requires good understanding of PHP, and some software engineering experience.

However, at the end of this article we came to the conclusion that OOP is most useful for polymorphism (also called [Dynamic Dispatch](https://en.wikipedia.org/wiki/Dynamic_dispatch)). It is not the subject of this article, but one of the main technical performance issue when using OOP comes also with the runtime polymorphism.

Other recommended readings:
* [Seven Virtues of a Good Object](http://www.yegor256.com/2014/11/20/seven-virtues-of-good-object.html)
* [A minimalist approach to Object Oriented Programming with PHP](http://www.tonymarston.net/php-mysql/minimalist-approach-to-oop-with-php.html)

## When it is a good idea to use OOP?
In the following text, the words **type** and **data structure** are used with the meaning of **class**.

Generally it is a good idea to use an OOP design when:
* You need classification / inheritance
* You need polymorphism
* You have multiple instances of the same type
* You have a single thread or immutable objects

### You need classification / inheritance

> You have a data structure with some properties and you need another type to use the same properties, at least some of them and add more properties to this structure - here you make use of **inheritance**

```php
class Shape {  
    protected $image;
    protected $color;
    protected $left;
    protected $top;
    // ...
}

class Circle extends Shape {
    private $radius;
    // ...
}

class Rectangle extends Shape {
    private $width;
    private $height;
    // ...
}
```

Note that you can have data structures without using OOP and write separate functions that make processing on these data structure. These functions can be generic or specific. 

That is because data structures are not necessary class instances. They can be also associative arrays, etc. This is usually called [Object Based Programming](https://en.wikipedia.org/wiki/Object-based_language) and it is a subset of OOP.

### You need polymorphism

> You have a basic default behaviour provided by base type and you need to override that behaviour and keep the same interface - of course, you need **polymorphism** here.

```php
class Shape {
    // ...
    public function draw() {
        // The default behaviour here is to throw an exception ...
        throw Exception('Not implemented');
    }
}

class Circle extends Shape {
    // ...
    public function draw() {
        return imageellipse( $this->image , $this->left, $this->top, 
            $this->width, $this->height, $this->color );
    }
}

class Rectangle extends Shape {
    // ...
    public function draw() {
        return imagerectangle( $this->image , $this->left, $this->top, 
            $this->left + $this->width, $this->top + $this->height, 
            $this->color );
    }
}
```

Of course this can be done in a procedural way:
```php
// type-hinting to make sure $shape is an instance of Shape
function Shape_draw(Shape $shape) { 
    switch (get_class($shape)) {
        case 'Circle': return Circle_draw($shape);
        case 'Rectangle': return Rectangle_draw($shape);
        default: // do nothing 
    }
    throw Exception('Not implemented');
}
```

In short term, we achieve the same result. But in the long term the approach is not the same because of the following scalability issues:
* each time when you create another class that derives from Shape, you must update the switch with another case
* since the dispatch table (this switch) is in a single place, all people who work on Shape's children must modify this file concurrently.


### You have multiple instances of the same type

> You have some classes that have **multiple instances**

```php
$c1 = new Circle($x1, $y1, $r1);
$c2 = new Circle($x2, $y2, $r2);
assert($c1 !== $c2); // This assertion does not fail
```

### You have a single thread or immutable objects

> You keep the usage of each object to a **single thread** or the object is **immutable**

From this point of view PHP is safe because its Application Server Model provides that each request is served on a single different thread from the HTTP Server thread poll.

## When it can be solved without OOP?
Of course, this is absolutely nothing wrong if your design have these traits - if that design solves a problem you have. But having simply used the **class** keyword is not going to magically make your code object oriented.

> if all you have is a hammer, everything looks like a nail

After all it is a large world, and there are a lot of choices out there. See:
* [Functional Programming](http://www.smashingmagazine.com/2014/07/dont-be-scared-of-functional-programming/)
* [Procedural Programming](https://en.wikipedia.org/wiki/Procedural_programming)

### All methods are static

> All your methods in a class are **static** and the class is used only to package these static methods. There is no instance of that class.

This can be solved in a procedural style: just pack function into a file (name it a module);

I am using this sometimes, but not with the hope to make my code object oriented. I can say it's exactly the other way around. PHP namespaces are broken, they are not compatible with existing legacy software, and class names prefix is widely supported instead of namespace (this includes [Haxe](http://haxe.org/), [PEAR](http://pear.php.net/) and a bunch of other tools ). So I am using this for practical, concrete reasons: to integrate well with other code which does not support namespaces.

Eventually you will note that **alternative namespaces** is one of [Barebone MVC Features](Barebone-MVC-Features).

###### Using namespaces

The use of **namespace** keywork is not making your design object oriented.

```php
namespace your\namespace;

function yourFunctionName() {
}

// How do I access this class from other files
require_once 'your/namespace.php';  

\your\namespace\yourFunctionName();

```

###### Using classes

The use of **class** keyword is not making your design object oriented.

```php
// Listing 'your/namespace.php'
class your_namespace {
    static public function yourFunctionName() {
    }
}

// How do I access this class from other files
require_once 'your/namespace.php';

// Note that there is no namespace here

your_namespace::yourFunctionName(); // <- still ugly
```
They are both equivalent with the following procedural style:

```php
// Listing 'your/namespace.php'
function your_namespace_yourFunctionName() {
}

// How do I access this class from other files
require_once 'your/namespace.php';

your_namespace_yourFunctionName(); // <- very ugly !
```

Now, why is this useful? Let's say we have the following Haxe code:

```haxe
package controller;

class Welcome {
    public function before(): Void {
    }
    static public function main(): Int {
        return 0;
    }
}
```
The generated PHP code looks like:

```php
// How it is the PHP code generated by the HaXe compiler
class controller_Welcome {
    public function before() {
    }

    static public function main() {
        return 0;
    }
}
```
And Barebone MVC just provides a clean way to access classes in the generated code.

```php
// How do I access this class from other PHP files (not generated by Haxe)
import('controller.Welcome');

$cntl = get_instance('controller.Welcome'); 
$cntl->before();  // This is so nice ...

controller_Welcome::main(); // Here you still have to use the full name
                            // more on this later -> replace with singleton
// But php allows you to invoke a static function on an object
$cntl->main(); // while Haxe (better imho) prevents you from doing this
```

###### More procedural style
```php
require_once 'controller/Welcome.php'; // still acceptable

$cntl = controller_Welcome_new();   // <- it's awful
controller_Welcome_before($cntl);
// that's a reason to switch to alternative namespaces

```

**Summary**: The use of namespace keyword won't make your code better. But remember to organize functions in files and files in folders. (you can think about this kind of organisation as namespacing); Maybe namespaces do not solve a particular problem for you, but avoiding namspaces at all costs, causes a problem for our project.

That's why Barebone MVC class loader provides support for alternative namespaces, without forcing you to use native PHP namespaces.

### All classes are singletons

> All your classes are **singletons**, or simply said you have a single instance of each class accessed from multiple places - this is not far from accessing globals created with new from outside the class (except access levels, speaking in terms of threads and memory storage);

###### Object Oriented

```php
// Listing file 'C.class.php'
class C {
    private function __construct() {}

    public function getInstance() {
        static $instance = null; // This is a local reference to a global state
        if (null == $instance) {
            $class = __CLASS__;
            $instance = new $class();
        }
        return $instance;
    }
}

// Listing of file where the class is used
require_once 'C.class.php';

$c1 = C::getInstance();
$c2 = C::getInstance();
assert($c1 !== $c2); // Warning: assert(): Assertion failed
```
###### Procedural

Ok, I am not advocating this style. Especially I don't recommend abusing globals, but it is just an illustration of the idea.

```php
// Listing file 'C.class.php'
class C {
}

function get_c_instance() {
    static $c_instance; // This is a local reference to a global state
    // If I will use the global keyword instead of static, 
    // the difference will be that the instance is available
    // outside this function,
    // so in terms of visibility but not in terms of shared storage

    if (null == $c_instance) {
        $c_instance = new C();
    }
    return $c_instance;
}

// Listing of file where the class is used
require_once 'C.class.php';

$c1 = get_c_instance();
$c2 = get_c_instance();
assert($c1 !== $c2); 
// Warning: assert(): Assertion failed
// (proven point)
```

The fact that I simply used the **class** keyword not going to make my code object oriented. Data structures existed prior to object orientation and local statics and globals were not introduced by OOP. So, keep in mind that we use the advantages of visibility attributes: _private_, _protected_, etc.

***

3. all your static methods use **static** members variables just because they are static and cannot use this - this design is equivalent with the singleton pattern; don't make this any harder;

***

4. all you need is **code reuse** and you don't need to access parent class properties or override parent behaviour - you don't need inheritance for code reuse - code reuse can be provided also by procedural programming;

***

5. when you must modify the state of objects **shared to multiple threads** - you may consider using [Functional Programmming](https://en.wikipedia.org/wiki/Functional_programming)