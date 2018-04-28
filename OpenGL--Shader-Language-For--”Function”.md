## Notes
- Function <sup>119/213, GLSLangSpec.4.50.pdf</sup>
  > - Each of the typeN must include a type and can optionally include parameter qualifiers.
  > - Only a precision qualifier is allowed on the return type of a function. 
  > - Formal parameters can have parameter, precision, and memory qualifiers, but no other qualifiers.
  > - Structures are also allowed as argument types. The return type can also be structure.
  > - Arrays are allowed as arguments and as the return type. In both cases, the array must be explicitly sized. An array is passed or returned by using just its name, without brackets, and the size of the array must match the size specified in the function's declaration.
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
    > - It is a compile-time or link-time error to declare or define a function main with any other parameters or return type.
  - Function Calling Conventions <sup>122/213, GLSLangSpec.4.50.pdf</sup>
    > - Functions are called by value-return
    > - This means input arguments are copied into the function at call time, and output arguments are copied back to the caller before function exit.
    - control what parameters are copied in/out
      > - in is used as a qualifier to denote a parameter is to be copied in, but not copied out
      > - out is used as a qualifier to denote a parameter is to be copied out, but not copied in
      > - inout is used as a qualifier to denote the parameter is to be both copied in and copied out.
      > - The order in which output parameters are copied back to the caller is undefined.
      > - A function parameter declared with no such qualifier means the same thing as specifying in
    - arguments  evaluate 
      > - All arguments are evaluated at call time, exactly once, in order, from left to right
      > - Evaluation of an inout parameter results in both a value and an l-value; the value is copied to the formal parameter at call time and the lvalue is used to copy out a value when the function returns.
      > - The order in which output parameters are copied back to the caller is undefined.
    > - Recursion is not allowed, not even statically.


## Specs & Courses
- [GLSLangSpec.4.50 pdf](https://www.khronos.org/registry/OpenGL/specs/gl/GLSLangSpec.4.50.pdf)
- [glspec44.core pdf](https://www.khronos.org/registry/OpenGL/specs/gl/glspec44.core.pdf)
- [How to Use ComputeShader in OpenGL@OSU](https://www.khronos.org/assets/uploads/developers/library/2014-siggraph-bof/KITE-BOF_Aug14.pdf)