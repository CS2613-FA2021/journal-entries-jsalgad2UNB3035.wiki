# Syntax & Semantics

### Variables

Variables are defined using the assignment operator, =. MATLAB is a weakly typed programming language because types are implicitly converted. It is an inferred typed language because variables can be assigned without declaring their type, except if they are to be treated as symbolic objects,[36] and that their type can change. Values can come from constants, from computation involving values of other variables, or from the output of a function.

### Vectors and matrices

A simple array is defined using the colon syntax: initial:increment:terminator.

Indexing is one-based, which is the usual convention for matrices in mathematics, unlike zero-based indexing commonly used in other programming languages such as C, C++, and Java.

Matrices can be defined by separating the elements of a row with blank space or comma and using a semicolon to terminate each row. The list of elements should be surrounded by square brackets []. Parentheses () are used to access elements and subarrays.

Sets of indices can be specified by expressions such as 2:4, which evaluates to [2, 3, 4]
A square identity matrix of size n can be generated using the function eye, and matrices of any size with zeros or ones can be generated with the functions zeros and ones, respectively.

Most functions accept arrays as input and operate element-wise on each element. For example, mod(2*J,n) will multiply every element in J by 2 and then reduce each element modulo n. MATLAB does include a standard for and while loops, but (as in other similar applications such as R), using the vectorized notation is encouraged and is often faster to execute.

# Supported Paradigms

MATLAB supports object-oriented programming including classes, inheritance, virtual dispatch, packages, pass-by-value semantics, and pass-by-reference semantics. However, the syntax and calling conventions are significantly different from other languages. MATLAB has value classes and reference classes, depending on whether the class has been handled as a super-class or not.

# Data Structures and Libraries

MATLAB supports structure data types. Since all variables in MATLAB are arrays, a more adequate name is "structure array", where each element of the array has the same field names. In addition, MATLAB supports dynamic field names.

# Under-the-hood
MATLAB is updated twice per year. In addition to new features and other improvements, each release has new bug fixes and smaller changes.
Moreover, it can call functions and subroutines written in the programming languages C or Fortran. A wrapper function was created allowing MATLAB data types to be passed and returned. MEX files (MATLAB executables) are the dynamically loadable object files created by compiling such functions.
