# Haxe, one language to rule them all

![One does not simply code php](http://4.bp.blogspot.com/-m-sqq6t8ZTM/VivcucTWufI/AAAAAAAANLk/WZKyplOjs7w/s320/boromir.jpg)

## PHP types in Haxe

### associativeArrayOfHash( )
```haxe
php.Lib.associativeArrayOfHash(hash : haxe.ds.StringMap<Dynamic>) : php.NativeArray
```
This acts as a **getter**, reading the value of the `array` inside `haxe.ds.StringMap<Dynamic>`.

### hashOfAssociativeArray( )
```haxe
php.Lib.hashOfAssociativeArray<T>(arr : php.NativeArray) : Map<String,T>
```
This acts as a **setter**, writing the value of the `array` inside `haxe.ds.StringMap<T>`.

### objectOfAssociativeArray( )
```haxe
php.Lib.objectOfAssociativeArray(arr : php.NativeArray) : Dynamic
```
This acts as a **factory**, creating a new `_hx_anonymous` instance.

### associativeArrayOfObject( )
```haxe
php.Lib.associativeArrayOfObject(ob : Dynamic) : php.NativeArray
```
This actually **casts** any object to an `array`.

### toPhpArray( )
```haxe
php.Lib.toPhpArray(a : Array<Dynamic>) : php.NativeArray
```
This acts as a **getter**, reading the value of `array` inside a `_hx_array`

### toHaxeArray( )
```haxe
php.Lib.toHaxeArray(a : php.NativeArray) : Array<Dynamic>
```
This acts as a **factory**, creating a new `_hx_array` instance.

### Example


One approach is to define Haxe externs (`NativeObject.hx`) for the native PHP implementation class (`NativeObject.php`), 
and then create a Haxe wrapper class around this extern class (`MyObject.hx`), 
to convert Haxe types to PHP types and back.

Implementation of `NativeObject::aPrettyFunction()` is the same for both Haxe wrapper and PHP wrapper case.

```haxe
extern class NativeObject {
    public function aPrettyFunction( php.NativeArray values ) : php.NativeArray;
}

class MyObject {
    private var nativeObject : NativeObject;

    public function new() {
        this.nativeObject = new NativeObject();
    }

    public function aPrettyFunction<T>( values : Array<T> ) : Array<T> {
        // Called function requires a PHP array
        var p1 : php.NativeArray      = php.Lib.toPhpArray(values);

        var result : php.NativeArray = this.nativeObject.aPrettyFunction(p1);

        // Called function returns a PHP array
        return php.Lib.toHaxeArray<T>(result);
    }
}
```

```php
class NativeObject {
    public function aPrettyFunction(array $values) {
        return array_map(function($x) { return $x + 1; }, $values);
    }
}
```

## Haxe types in PHP

* `_hx_lambda` - is a class of whose instances represents Haxe **lambda functions**
* `_hx_anonymous` - is a class that extends `stdClass` and it is used to represent Haxe **anonymous structures**
* `_hx_array` - is a class that implements `ArrayAccess` and `IteratorAggregate`, and it is used to represent a Haxe **array**

### Example

The other approach is to create a PHP wrapper class (`MyObject.php`) around the native PHP implementation (`NativeObject.php`).
This wrapper will convert Haxe types to PHP types and back. 
Then, Haxe externs (`MyObject.hx`) must be declared for this wrapper.

Implementation of `NativeObject::aPrettyFunction()` is the same for both Haxe wrapper and PHP wrapper case.

```haxe
extern class MyObject {
    public function aPrettyFunction<T>( values : Array<T> ) : Array<T> ;
}
```

```php

class MyObject {
    public function aPrettyFunction(_hx_array $values) {
        // Called function requires a PHP array
        $p1 = $values->a;
        $obj = new NativeObject();
        
        $result = $obj->aPrettyFunction($p1);
        
        // Called function returns a PHP array
        return new _hx_array($result);
    }
}

class NativeObject {
    public function aPrettyFunction(array $values) {
        return array_map(function($x) { return $x + 1; }, $values);
    }
}
```

## Inlining constants

```haxe
class Test {
    @:extern
    inline static public var CONSTANT_NAME = value;
}
```

~~If `@:extern` is ommited, CONSTANT_NAME won't be generated in the target code but it will be replaced with `value`.~~

In haxe 4 I will use:

```haxe
extern abstract FetchMode(Int) {
    static final ADODB_FETCH_DEFAULT : FetchMode;
}
```

## Enums you may be used with

```haxe
@:enum
abstract HttpStatus(Int) {
  var NotFound = 404;
  var MethodNotAllowed = 405;
}
```

## Typeof macro

```haxe
import haxe.macro.Expr;

/** 
    Using this will cause a compilation error:
    'Invalid field access : Boot'
**/
macro static public function typeof(e:ExprOf<String>) {
    return macro untyped __typeof__($e);
}
```

## Exposing JavaScript symbols

```haxe
@:expose('barebone')
class Js {
}
```

## Using extern JavaScript symbols
```haxe
@:native('$.jStorage')
extern class JStorage {
}
```

## Getting enum member name
```haxe
enum Color {
    Red;
    Green;
    Blue;
}

class EnumTest {
    public static function main():Void {
        var c:Color = Red;
        trace(Type.enumConstructor(c));
    }
}

```

## Server Side Web Methods

http://api.haxe.org/haxe/web/Request.html

##### Request.getParams()
```haxe
haxe.web.Request.getParams ():Map<String, String>
// alias of: php.Web.getParams()
```
Returns the current page GET and POST parameters (only GET parameters for Javascript)

##### Request.getURI()

```haxe
haxe.web.Request.getURI ():String
// alias of: php.Web.getURI()
```
Returns the original request URL (before any server internal redirections)

##### Request.getHostName()

```haxe
haxe.web.Request.getHostName ():String
// alias of: php.Web.getHostName();
```
Returns the local server host name

http://api.haxe.org/php/Web.html

##### Web.getParams()

```haxe
php.Web.getParams(): Map<String,String> 
```
Returns the GET and POST parameters.

##### Web.getParamValues(param)

```haxe
php.Web.getParamValues( param : String ) : Array<String>
```
Returns an Array of Strings built using GET / POST values.
If you have in your URL the parameters `a[]=foo;a[]=hello;a[5]=bar;a[3]=baz` then
`php.Web.getParamValues("a")` will return `["foo","hello",null,"baz",null,"bar"]`.

##### Web.getHostName()
```haxe
php.Web.getHostName() : String
```
Returns the local server host name

##### Web.getClientIP()
```haxe
php.Web.getClientIP() : String 
```
Surprisingly returns the client IP address.

##### Web.getURI()

```haxe
php.Web.getURI() : String
```
Returns the original request URL (before any server internal redirections).

##### Web.redirect()
```haxe
php.Web.redirect( url : String ) : Void
```
Tell the client to redirect to the given url ("Location" header).

##### Web.setHeader()
```haxe
php.Web.setHeader( h : String, v : String ) : Void
```
Set an output header value. If some data have been printed, the headers have
already been sent so this will raise an exception.

##### Web.setReturnCode(code)
```haxe
php.Web.setReturnCode( r : Int ) : Void
```
Set the HTTP return code. Same remark as `php.Web.setHeader()`.
See status code explanation here: http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html

##### Web.getClientHeader(name)

```haxe
php.Web.getClientHeader( k : String ) : String 
```
Retrieve a client header value sent with the request.

**Remark**: this function is using `getClientHeaders()` which is using `$_SERVER`
instead of `getallheaders()`. `getallheaders` is more accurate in terms of headers
Than `$_SERVER`, since `$_SERVER` does not contain only headers and does not contain
all the received headers. However, headers are prefixed with `HTTP_` in `$_SERVER`

##### Web.getClientHeaders()
```haxe
php.Web.getClientHeaders() : List
```
Retrieve all the client headers.

##### Web.getParamsString()

```haxe
php.Web.getParamsString() : String
```
Returns all the GET parameters `String`
which is actually `$_SERVER['QUERY_STRING']` ... nothing else

##### Web.getPostData()

```haxe
php.Web.getPostData():String
```
Returns all the POST data. POST Data is always parsed as
being `application/x-www-form-urlencoded` and is stored into
the getParams hashtable. POST Data is maximimized to 256K
unless the content type is `multipart/form-data`. In that
case, you will have to use `php.Web.getMultipart()` or
`php.Web.parseMultipart()` methods.

##### Web.getCookies()

```haxe
php.Web.getCookies():Map<String,String>
```
Returns an hashtable of all Cookies sent by the client.
Modifying the hashtable will not modify the cookie, use `php.Web.setCookie()` 
instead.

##### Web.getAuthorization()

```haxe
php.Web.getAuthorization() : { user : String, pass : String }
```
Returns an object with the authorization sent by the client (Basic scheme only).

##### Web.getCwd()

```haxe
php.Web.getCwd() : String
```
Get the current script directory in the local filesystem.
Basically `dirname($_SERVER['SCRIPT_FILENAME'])`
