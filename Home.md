# Varex Overview

Varex is a variational execution engine for PHP (see [VarexJ](https://github.com/meinicke/VarexJ) for a Java version and the original [Varex](https://github.com/git1997/VarExecution) implementation for a previous implementation for PHP)

## Code structure

The `hessian` and `kernel` projects are taken from the original quercus implementation and have not been modified. 

Subproject `quercus` contains the actual interpreter, which has been heavily modified to support variation. It also includes a number of tests for the interpreter, written in Scala. Package `edu.cmu.cs.varex` contains the new variational abstractions, especially type `V` and `VMap`; `V.one` and `V.choice` are constructors to create `V` data structures and class `VHelper` contains many utility functions. 

`phptests` contains a test suite lifted from the [Zend php interpreter](https://github.com/php/php-src/) and `wordpress` contains a copy of the [Wordpress](https://wordpress.org/) source code with a small test suite that can run the main page with Varex.