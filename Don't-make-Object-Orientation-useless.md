First I must disclaim this article contents and remind you that in the fact [Nobody Agrees On What OOP Is](http://c2.com/cgi/wiki?NobodyAgreesOnWhatOoIs). You don't have to agree, or to argue, this is written as a guideline for the current project.

##### When it is a good idea to use OOP?
In the following text, the words **type** and **data structure** are used with the meaning of **class**.

Generally it is a good idea to use an OOP design when:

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

> You have a basic default behaviour provided by base type and you need to override that behaviour and keep the same interface - of course, you need **polymorphism** here.

```php
class Shape {
    // ...
    public function draw() {
        // The default behaviour here is to throw an exception ...
        throw Exception('Not implemented');
    }
}

class Circle {
    // ...
    public function draw() {
        return imageellipse( $this->image , $this->left, $this->top, 
            $this->width, $this->height, $this->color );
    }
}

class Rectangle {
    // ...
    public function draw() {
        return imagerectangle( $this->image , $this->left, $this->top, 
            $this->left + $this->width, $this->top + $this->height, 
            $this->color );
    }
}
```

3. you have some classes that have **multiple instances**
4. you keep the usage of each object to a **single thread** or the object is **immutable**

##### When you probably shouldn't be used OOP?
Of course, this is absolutely nothing wrong if your design have these traits, but make sure that is not the primary reason for choosing to go for objects. 

> if all you have is a hammer, everything looks like a nail

After all it is a large world, and there are a lot of 
[choices](https://en.wikipedia.org/wiki/Programming_paradigm) out there.

1. all your methods in a class are **static** and the class is used only to package these static methods - this can be solved in a procedural style; pack function into a namespace
2. all your classes are **singletons**, or simply said you have a single instance of each class accessed from multiple places - this is not far from accessing globals created with new from outside the class;
3. all your static methods use **static** members variables just because they are static and cannot use this - this design is equivalent with the singleton pattern; don't make this any harder;
4. all you need is **code reuse** and you don't need to access parent class properties or override parent behaviour - you don't need inheritance for code reuse - code reuse can be provided also by procedural programming;
5. when you must modify the state of objects **shared to multiple threads** - you may consider using [Functional Programmming](https://en.wikipedia.org/wiki/Functional_programming)

Recommended readings:
* [Seven Virtues of a Good Object](http://www.yegor256.com/2014/11/20/seven-virtues-of-good-object.html)