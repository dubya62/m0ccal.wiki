# Preprocessor
* Like in C, the preprocessor is one of the first things that runs.
* You can imagine that the preprocessor is completely separate from the programming language itself

## Preprocessor Directives
* A preprocessor directive is a statement that begins with `#`
* Directives must be on a line by themselves (indentation and comments are fine)

## Supported Directives
* import [import](https://github.com/dubya62/m0ccal/wiki/Preprocessor#import-directive)

## Import directive
* Normal example (importing everything from a file)
```
// import everything from testfile
#import testfile.*

// requires typing the entire location out
testfile.TestClass.testFunction()
```
* Leading `.` go up a parent directory
```
// import TestClass from ../../testfile
#import ..testfile.TestClass

// requires typing the entire location out
..testfile.TestClass.testFunction()
```
* Luckily, `use-as` allows aliasing long path names for an entire scope
```
#import ..testfile.TestClass

use TC as ..testfile.TestClass

TC.testFunction()
/* Expands to:
..testfile.TestClass.testFunction()
*/
```
* You can traverse directories with import statements
```
#import testdir1.testdir2.testfile.TestClass

testdir1.testdir2.testfile.TestClass.testFunction()
```
* Using the `*` operator recursively searches directories
```
#import testdir1.*
// assuming this exists: testdir1.testdir2.testfile.TestClass

testdir1.testdir2.testfile.TestClass.testFunction()
```


