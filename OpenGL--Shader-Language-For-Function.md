## Notes
- Function
  > - Each of the typeN must include a type and can optionally include parameter qualifiers.
  > - Only a precision qualifier is allowed on the return type of a function. 
  > - Formal parameters can have parameter, precision, and memory qualifiers, but no other qualifiers.
  - Function names overload
    > - The same function name can be used for multiple functions, as long as the parameter types differ.
    > - When function calls are resolved, an exact type match for all the arguments is sought.
    > - Mismatched types on input parameters (in or inout or default) must have a conversion from the calling
argument type to the formal parameter type.
    > - Mismatched types on output parameters (out or inout) must have a conversion from the formal parameter type to the calling argument type.
    > - How to determine which match is best. <sup>121/213,GLSLangSpec.4.50 pdf</sup>
  - function **main**
    > - The function main is used as the entry point to a shader executable.
    > - A shader need not contain a function named main, but one shader in a set of shaders linked together to form a single shader executable must, ora link-time error results.
    > - This function takes no arguments, returns no value, and must be declared as a certain type.


## Specs & Courses
- [GLSLangSpec.4.50 pdf](https://www.khronos.org/registry/OpenGL/specs/gl/GLSLangSpec.4.50.pdf)
- [glspec44.core pdf](https://www.khronos.org/registry/OpenGL/specs/gl/glspec44.core.pdf)
- [How to Use ComputeShader in OpenGL@OSU](https://www.khronos.org/assets/uploads/developers/library/2014-siggraph-bof/KITE-BOF_Aug14.pdf)