### For Developers
* Rapid development of web applications based on [Front Controller Pattern](http://www.martinfowler.com/eaaCatalog/frontController.html) via **runtime method invocation**;
* A simple skeleton to grasp and start develop swiftly
* Class loader provides support for **alternative namespaces**, without forcing you to use native PHP namespaces, but with the ability to import [Native Namespaces](Native-Namespaces)

#### Front Controller 

Some developers think that a front controller consists in code which duplicates what the web server already does. This is not the case. It is a matter of choice and strong arguments against front controller are cause by some confusion related to web technology concepts. 

Arguments that Front Controller do not fit DRY principle do not hold, and they come from a lack of practical experience building large systems.

First, runtime method invocation is provided by [call_user_func()](https://secure.php.net/manual/en/function.call-user-func.php) and this functionality cannot be provided by the webserver itself. Then the router functionality is not mandatory and it can be replaced with **mod_rewrite**. In fact this is how **Barebone MVC** started, with **RewriteRules** in **.htaccess** instead of having a router.