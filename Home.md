Welcome to the Coding Standards Wiki! The idea of this wiki is to document whatever coding practices should we consider as standards. To contribute, please attain to the follow guidelines:

# <a name="contents"></a>Contents
1.  _[Coding Standards](#coding-standards)_: Anything that has to do with coding itself so that it's more readable, this includes naming variables, functions, and classes, code indenting, etc.

2.  _[Software Thinking](#software-thinking)_: Before starting to write a piece of software...

3.  _[Development Workflow](#development-workflow)_: For now, mostly focused on R, general guide lines for developing Statistical Software.

4.  _[Misc](#misc)_ 

# <a name="coding-standards"></a>Coding Standards

## General Overview

1. The 80 characters rule.
2. When possible, structure your code as sections/files, with files holding similar functions
   and sections to give internal structure to your file.
3. Use white space for indenting, 4 characters.
4. Explain yourself: Add comments.

## Control-flow statements

1.  Single line `if`
    
    ```r
    # If it's only a single like
    if (...)
        ...then...
    ```
    
2.  Multiple lines `ifelse`
    
    ```r
    # Several blocks
    if (...) {
        ...then...
    } else {
        ...
    }
```

## Variable/Objects names

1. Never use dots to name objects, e.g. `my.object`. Both R and C++ use the dot symbol to access (or call) methods.
2. Whenever possible, use informative names, e.g. `loglike` instead of `var1`

# <a name="software-thinking"></a> Software Thinking

# <a name="development-workflow"></a> Development Workflow

# <a name="extra"></a>Extra

## R-packages

1. Use devtools
2. Use travis-ci
3. Use roxygen
4. Use testthat + codecov

## More references

* _The Art of R programming_
* _R packages_