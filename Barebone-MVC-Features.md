### For Developers
* Rapid development of web applications based on [Front Controller Pattern](http://www.martinfowler.com/eaaCatalog/frontController.html) via **Runtime Dynamic Dispatching**;
* A simple skeleton to grasp and start develop swiftly
* Class loader provides support for **alternative namespaces**, without forcing you to use native PHP namespaces, but with the ability to import [Native Namespaces](Native-Namespaces)

#### Front Controller Pattern misunderstood

Some developers think that a front controller consists in code which duplicates what the web server already does. This is not the case. They make a confusion between a **router** and a **dispatcher**, and they do not fully understand the concept of an **entry point**.

Let me explain. DRY (Do not repeat yourself) principle states that: “Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.” [- Wikipedia](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself). 

As a visibile consequence:  _When the DRY principle is applied successfully, a modification of any single element of a system does not require a change in other logically unrelated elements._

One can have this argument:
> Each of my page controllers starts with the command initSession(), so the same copy of the standard initialisation code is always executed before the page controller does the rest of its stuff. 

But this is not a valid argument because _if you need to modify the standard initialisation code sequence you will have to modify this code in all places where it occurs_. That mainly violates some basic principles of programming like: put repeatable statements into functions and use that function further.

Of course, it is just another option, another implementation on how to achieve the same result. But for sure with different maintenance consequences.

**The router is optional** in the front controller and you may still want to use **mod_rewrite**. The invocation of the method on the controller is done via basic PHP functionality: [call_user_func()](https://secure.php.net/manual/en/function.call-user-func.php), and it does not replicate Apache implementation. Apache does not provide such functionality, just some developers choose to emulate this using different PHP files.
