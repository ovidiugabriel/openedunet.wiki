## C preprocessor for JavaScript

We are using the C preprocessor (CPP for short) to process JavaScript files. 

The command used is:

```bash
gcc -E -P -xc filename.in.js > filename.js
```

The GCC preprocessor can also be invoked using `cpp` command.

```bash
cpp -P  filename.in.js > filename.js
```

Here it is an example:

Let's say we have a file called **debug_test.in.js**
```cpp
#include "debug_config.in.js"

#if DEBUG
console.log('Debug is on');
#endif
```

And configuration file is **debug_config.in.js**
```cpp
#define DEBUG  0
```
Running the preprocessor we will have an empty **debug_test.js**

You can define flags in the build script so you will have:

```bash
DEFINES=-DDEBUG
cpp -P $1 $DEFINES > $2
```

## C preprocessor for CoffeeScript

Since in CoffeeScript the hash symbol is used for comments and escaping it requires a different approach.

###### Use [digraphs](https://en.wikipedia.org/wiki/Digraphs_and_trigraphs#C)

For example 
```coffee
%:define DEBUG 0
``` 
will be used instead of 
```cpp
#define DEBUG 0
```

###### Prefix CoffeeScript comments with C++ single-line comment token

```cpp
//# This is a valid comment
```

and it will be used instead of

```coffee
#This comment is not valid
```

###### Triple hash `###` comments are ignored by the GCC preprocessor
And in this case there is no need for any workarounds.

## C preprocessor for CSS

```css

#define TRANSITION(a, b, c)    \
    -webkit-transition: a b c; \
    -moz-transition: a b c;    \
    -o-transition: a b c;      \
    transition: a b c

.left-column, .expand-left {
    TRANSITION( all, 0.5s, ease );
}
```

And the output will be:

```css
.left-column, .expand-left {
    -webkit-transition: all 0.5s ease; 
    -moz-transition: all 0.5s ease; 
    -o-transition: all 0.5s ease; 
    transition: all 0.5s ease;
}
```

Or you can use [SCSS](http://sass-lang.com/guide) instead; Here is a compiler for SCSS written in PHP: [scssphp](http://leafo.net/scssphp/)

Other CSS preprocessors:
* Sass (just a pythonic syntax for SCSS)
* [LESS](http://lesscss.org/) (full name is 'less css')
* [Stylus](http://stylus-lang.com/)
* [PostCSS](http://postcss.org/)