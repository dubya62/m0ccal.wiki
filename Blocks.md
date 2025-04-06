# m0ccal's syntax is based on block scopes

## What is a block?
```
class Test:
    pass
         pass
    pass

class Test{
pass
}
```
* A block is denoted either by braces or a colon followed by an indented section of code
* Unlike python, m0ccal only requires that indention does stays the same or greater than the first line to still be considered within the block

## Different types of blocks
* C block
    * Allows putting C code directly into the output of the compiler 
```
c:
    #include <sdtio.h>
    int println(char* message){
        printf("%s\n", message);
    }

```
* | block
    * A test case to be run by the compiler when in test mode
    * Allows quick testing of new functions
* & block
    * A documentation block
    * Anything inside is treated as a comment and is not included in the final output
* \* block
    * A constraint block
    * If it is possible for any of the conditions inside to be false, throw a compile-time error
* ~ block
    * An assume block
    * The compiler assumes that all of the conditions inside will be true
```
let result = someFunc(3)
~:
    result > 2
// The compiler will now assume that result is greater than 2 no matter the contents of someFunc
```
* class block
    * normal class block for OOP code
* function block
    * normal function block
* pattern block
    * pattern matching block
    * basically a switch-case in other languages but with more pattern matching features (and the ability to call itself)
    * acts as if it is a function
* struct block
    * A class block that is implemented in C code already
* api block
    * A function block that is implemented in C code already
    * Allows writing a wrapper directly around C code
* operator block
    * A function block that defines an operator for a certain type





