The **Parameters** module must satisfy the following design goals:
* have the same interface to access input parameters for all kind of applications (native applications, command-line scripts and both server-side and client-side scripts for web applications);
* allow us to use a cross-platform technology to recompile the same code and use it on any platform;

So, for example, the big deal about having yet another wrapper class is that you won't use `php.Web.getParams()` anymore because it only works on the PHP web target. Not only that `php.Web` class is not working for other technologies than PHP, but it is not even working for CLI (Command Line Interface) PHP scripts.
