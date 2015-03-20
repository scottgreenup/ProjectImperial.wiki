# Files
## Naming
All files are in UpperCamelCase.

Generally speaking defining code goes in source and inline files and header files are for declarations only. The only case where defining code can go into the header file is when it is a blank function, i.e. `{}` which may be the case with classes. The exception to the exception is constructor definitions always go in the source file, if they use an initialization list.

The name of the file should be descriptive of what is in the file. For example, if we have these functions inside a `.cpp` file for some reason:
```
void RenderScene() { ... }
void RenderObject() { ... }
void DoShaderStuff() { ... }
```
Then the following names might be appropriate:
* `RenderFunctions.cpp`
* `RenderHelperFunctions.cpp`

These would be okay names or bad names, because they aren't descriptive of the whole file.
* `RenderScene.cpp`
* `Rendering.cpp`
* `Drawing.cpp`

Here are the suffixes that we use:

| File Type        | Suffix  |
|:-----------------|:--------|
| C++ Header File  | `.h`    |
| C++ Source File  | `.cpp`  |
| C++ Inline File  | `.inl`  |
| Vertex Shader    | `.vert` |
| Fragment Shader  | `.frag` |

## Layout
The project hierarchy is given below for a quick overview, more detail is below it.
```
.
├── bin
|   ├── release
|   ├── debug
│   └── <binaries>
├── lib
│   └── <libraries>
├── makefile
├── README.md
├── shaders
|   ├── Vertex Shader File (.vert)
│   └── Fragment Shader File (.frag)
└── src
    ├── C++ Source Files
    ├── C++ Header Files
    └── C++ Inline Files
```


