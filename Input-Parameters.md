## Design Goals

The **Parameters** module must satisfy the following design goals:
* have **the same interface to access input parameters** for all kind of applications: 
  * native applications
  * mobile applications
  * command-line scripts 
  * server-side web application
  * client-side scripts for web applications (includes mobile hybrid apps)
  * browser extensions
* allows  to use a cross-platform technology to recompile the same code and use it on any platform;
* works to get parameters in environments where you don't have **GET** / **POST** methods or **cookies**, and you cannot make calls to get such input;

## Solved Problem

For example, `php.Web.getParams()` works only on the PHP web target. Not only that `php.Web` class is not working for other technologies than PHP, but it is not even working for CLI (Command Line Interface) PHP scripts.

## Interface

| Documentation Pseudo-Type | Strong Type                 | Function            | Haxe class
|---------------------------|-----------------------------|---------------------|-------------
| `list`                    | [SplFixedArray](http://php.net/manual/en/class.splfixedarray.php) | <del>`getArguments()`</del>  | [Array<String>](https://api.haxe.org/Array.html)
| `dict`                    | [ArrayObject](http://php.net/manual/en/class.arrayobject.php)     | <del>`getParameters()`</del> | [StringMap<String>](https://api.haxe.org/haxe/ds/StringMap.html)

Conversion is done using a helper similar to `Arr::toAssoc()` (see: https://fuelphp.com/docs/classes/arr.html)

```php
// ArrayObject Console::getParameters();
// SplFixedArray Console::getArguments();
```
Basically we have two different functions, based on the return type. 
* <del>`getArguments()`</del> - used to get a list of **positional arguments**
* <del>`getParameters()`</del> - used to get  a collection of **named parameters**


###### Console Constructor

```php
Console::Console([string shortopts[, array longopts]]) /* Constructor */
```

###### <del> Console::getParameters() </del>

```php
// ArrayObject Console::getParameters()
```

###### <del> Console::getArguments() </del>

```php
// SplFixedArray Console::getArguments()
```

###### Console::argsToAssoc()
```php
ArrayObject Console::argsToAssoc(SplFixedArray args) [static]
```

###### Console::run()
```php
int Console::run([callable main = 'main'[, string argv0]])
```
##### Capabilities

Here it is what **Input Parameters** module is able to extract:

Sources are:
* `STDIN` - The standard console input, the format is similar with that of `QUERY_STRING` but is is used for **POST** requests. (`php://input` or `$HTTP_RAW_POST_DATA` in older versions)
* `argv` - Entry point arguments, as a vector of strings.
* `getopts` - More advanced command line parsing
* `PATH_INFO` - An environment variable (available also as `$_SERVER['PATH_INFO']`)
* `QUERY_STRING` - An environment variable (available also as `$_SERVER['QUERY_STRING']`)

When `QUERY_STRING` or `STDIN` are in standard query string format, they are automatically parsed to extract `GET` and `POST` data.

Formats are:

[RFC 3986](http://tools.ietf.org/html/rfc3986) -  Uniform Resource Identifier (URI): Generic Syntax

```
 reserved    = gen-delims / sub-delims
 gen-delims  = ":" / "/" / "?" / "#" / "[" / "]" / "@"
 sub-delims  = "!" / "$" / "&" / "'" / "(" / ")"
                  / "*" / "+" / "," / ";" / "="
```

* [Query string](http://en.wikipedia.org/wiki/Query_string) - ampersand (`&`) separated, used for `QUERY_STRING` and `STDIN` sources;
* [argparse](https://docs.python.org/3.5/library/argparse.html#module-argparse) - generic name for what [getopts()](http://php.net/manual/en/function.getopt.php) actually does; `argv` used as source;

###### string

| Source         | Request URI     | Type     | Comment                         |
|----------------|-----------------|----------|---------------------------------|
| `STDIN`        |                 | `string` | POST data as string             |

###### dict

| Source         | Request URI     | Type     | Comment                         |
|----------------|-----------------|----------|---------------------------------|
| `STDIN`        |                 |          |                                 |
| `getopts()`    |                 | `dict`   |                                 |
| `$_REQUEST`    |                 | `dict`   | GET, POST and COOKIE parameters |
|                |                 | `dict`   | GET and POST parameters         |
| `$_COOKIE`     |                 | `dict`   | Cookies sent by the client      |
| `QUERY_STRING` (or `$_GET`) | `?a=1&b=2&c=3`  | `dict`   | `getParams()` must be used |
| `PATH_INFO`    | `/a/1/b/2/c/3`  | `dict`   | |
| `PATH_INFO`    | `/{"a":"1","b":2","c":"3"}` | `dict` | datatype is infered from the input |
| `PATH_INFO`    | `/a=1,b=2,c=3,d=4,e=5` | `dict` | datatype is infered from the input |

###### list

| Source         | Request URI     | Type     | Comment                         |
|----------------|-----------------|----------|---------------------------------|
| `STDIN`        |                 |          |                                 |
| `argv`         |                 | `list`   |                                 |
| `QUERY_STRING` | `?Welcome/About` | `list` | |
| `QUERY_STRING` | `?Welcome:About` | `list` | |
| `PATH_INFO`    | `/1/2/3`  | `list`   | needs explicit data type request to get a list (another function call or a parameter) |
| `PATH_INFO`    | `/Welcome:About` | `list` | |
| `PATH_INFO`    | `/1,2,3,4,5` | `list` | datatype is infered from the input |

