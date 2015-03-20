# Classes
## Naming
The class name should be `UpperCamelCase`.
The member variables should be `m_lowerCamelCase`, public member variables drop the `m_`
The member functions should be `UpperCamelCase`.

## Layout
There are 2 files for code, possibly 3. The source file `.cpp`, the header file `.h`, and the inline files `.inl`.
* The header files contain only declarations and `{}` functions are allowed. They can also contain inline functions.
* The source files contain all definitions and static variable initialisations.

## Include Guards
Include guards are a must for all header files and are in the following format: `_FILENAME_H_`
```
#ifndef _FILENAME_H_
#define _FILENAME_H_
// ...
#endif//_FILENAME_H_
```

## Private vs Protected vs Public
The order is:
  1. `public:`
  2. `protected:`
  3. `private:`
Public is for functions and for frequented member variables.
Protected is for private inherited variables.
Private is for member variables and for unimplemented functions.

## The Rule of Three
The class should contain all three of the following, if it contains just one of the following:
```
FooBar();
FooBar(const FooBar& copy);
FooBar& operator= (const FooBar& copy)
```
