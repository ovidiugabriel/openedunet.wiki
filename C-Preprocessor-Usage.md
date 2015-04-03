We are using the C preprocessor (CPP for short) to process JavaScript files. 

The input is a **.js** file and the output is a **.jsi** file (which is according to the standard extension convention, that is: A preprocessed *.i file is an output of the C/C++ preprocessor. It is usually this extension which is characteristic of files created as the preprocessor output. )

The command used is:

```
gcc -E -P -xc filename.js > filename.jsi
```

Here it is an example:

Let's say we have a file called **debug_test.js**
```
#include "debug_config.js"

#if DEBUG
    console.log('Debug is on');
#endif
```

And configuration file is **debug_config.js**
```
#define DEBUG  0
```
Running the preprocessor we will have an empty **debug_config.jsi**

##### CPP is not fun
We are not using the C preprocessor for PHP files.