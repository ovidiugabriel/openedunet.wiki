* [Cookie](https://github.com/ovidiugabriel/openedunet/blob/master/bbmvc/includes/Cookie.class.php)

```php
// Static methods
Cookie::set(string key, string value):bool [static]
Cookie::get(string key, string defaultValue [, type] ):string [static]
Cookie::exists(string key):bool [static]

// Object methods
Cookie::getDomain():string
Cookie::getMaxAge():int
Cookie::getName():string
Cookie::getPath():string
Cookie::getSecure():bool
Cookie::getValue():string
```

* [Server](https://github.com/ovidiugabriel/openedunet/blob/master/bbmvc/includes/Server.class.php)
```php
Server::htmlEncode(string in):string
Server::mapPath(string in):string
Server::urlEncode(string in):string 
```
* [Request](https://github.com/ovidiugabriel/openedunet/blob/master/bbmvc/includes/Request.class.php)
```php
Request::getCookie(string cookieName):string
Request::getCookies():array
Request::getForm(string name):string
Request::getForms(string name):array
Request::getFormNameValue():array
Request::getServerVariable(string variableName):string
Request::binaryRead(int count):array
Request::getTotalBytes():int
```
* [Response](https://github.com/ovidiugabriel/openedunet/blob/master/bbmvc/includes/Response.class.php)
```php
Response::addCookie(Cookie cookie [, bool http_only = false] ):bool
Response::addHeader(string name, string value [, bool replace = false 
    [, int http_response_code = 0]] ):void
Response::flush():void
Response::getBuffer():bool
Response::getCacheControl():string
Response::getCharSet():string
Response::getContentType():string
Response::getExpires():int
Response::getExpiresAbsolute():string
Response::getStatus():string
Response::redirect(string url):void
Response::setBuffer(bool buffering):void
Response::setCacheControl(string cacheControl):void
Response::setContentType(string contentType):void
Response::setExpires(int expiresMinutes):void
Response::setExpiresAbsolute(string expiresAbsolute):void
Response::setStatus(string status):void
```