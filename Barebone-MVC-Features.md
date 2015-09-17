### For Developers
* Rapid development of web applications based on [Front Controller Pattern](http://www.martinfowler.com/eaaCatalog/frontController.html) via **runtime method invocation**;
* A simple skeleton to grasp and start develop swiftly
* Class loader provides support for **alternative namespaces**, without forcing you to use native php namespaces, but with the ability to import [Native Namespaces](Native-Namespaces)

#### Front Controller 

Some developers think that a front controller consists in code which duplicates what the web server already does. This is not the case. I can rather say it is just a matter of choice.

(1) php runtime method invocation is provided by [call_user_func()](https://secure.php.net/manual/en/function.call-user-func.php) and this functionality cannot be provided by the webserver itself. 

(2) the router functionality is not mandatory and it can be replaced with **mod_rewrite**. In fact this is how **Barebone MVC** started, with **RewriteRules** in **.htaccess** instead of having a router.

(3) having a single entry point provides better security and maintenance, this comes from practical experience in building large systems. The practical result is confirmed by static code analysis:  quantitative measurements on the control flow graph;