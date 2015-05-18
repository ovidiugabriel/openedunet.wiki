The **Parameters** module must satisfy the following design goals:
* have **the same interface to access input parameters** for all kind of applications (native applications, mobile applications, command-line scripts and both server-side and client-side scripts for web applications);
* allows  to use a cross-platform technology to recompile the same code and use it on any platform;
* works to get parameters in environments where you don't have **GET** / **POST** methods or **cookies**, and you cannot make calls to get such input;

For example, `php.Web.getParams()` works only on the PHP web target. Not only that `php.Web` class is not working for other technologies than PHP, but it is not even working for CLI (Command Line Interface) PHP scripts.

##### Legend
| Doc Pseudo-Type | Strong Type                 |
|-----------------|-----------------------------|
| `list`          | `Array<String>`             |
| `dict`          | `Map<String, String>`       |

##### Capabilities

Here it is what **Input Parameters** module is able to extract:

| Source         | Request URI     | Type   |
|----------------|-----------------|--------|
| `QUERY_STRING` | `?a=1&b=2&c=3`  | `dict` |
| `PATH_INFO`    | `/a/1/b/2/c/3`  | `list` |
