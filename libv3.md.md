# HBL libv3

The HyPhy batch language (HBL) library *libv3* is a collection of utility functions that are commonly used in a variety of analyses.  

Version 3 introduced a large number of necessary changes.  One of the major changes was the implementation of namespaces in the HBL.  Before, all variables were automatically and irrevocably declared at a global scope, which meant that declaring or modifying a variable `i` in one HBL script could affect the result in another script being run concurrently.  This was a really bad thing!  


## Function libraries

The function library files are located in the directory `res/TemplateBatchFiles/libv3`.   

* `function` - used to declare a function (subroutine) in HBL.  All variables within the function are at global scope.

* `lfunction` - a modified version of HBL function declaration such that any variables declared within the function are at local scope.

