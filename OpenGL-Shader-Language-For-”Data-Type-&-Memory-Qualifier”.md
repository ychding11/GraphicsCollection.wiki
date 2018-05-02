## Notes
- GL_ARRAY_BUFFER : Vertex attributes <sup>55, 77/784, glspec44.core.pdf</sup>
- GL_SHADER_STORAGE_BUFFER : Read-write storage for shaders <sup>55, 77/784, glspec44.core.pdf</sup>
- GL_STATIC_DRAW : data store's performance hit of buffer objects<sup>62, 84/784, glspec44.core.pdf</sup>
- MapBufferRange <sup>65, 87/784, glspec44.core.pdf</sup>
  > All or part of the data store of a buffer object may be mapped into the client’s address space 
- void MemoryBarrier( bitfield barriers )
  > defines a barrier ordering the memory transactions issued prior to the command relative to those issued after the barrier. Memory transactions performed by shaders are considered to be issued by the rendering command that triggered the execution of the shader.
- work group    
  > A work group is a collection of shader invocations that execute the same code, potentially in parallel. An invocation within a work group may:
  > - share data with other members of the same work group through shared variables 
  > - issue memory and control barriers to synchronize with other members of the same work group.
- `void DispatchCompute( uint num groups x, uint num groups y, uint num groups z )`<sup>491, 513/784, glspec44.core.pdf</sup>
   - num groups x, num groups y and num groups z specify the number of local work groups that will be dispatched in the X, Y and Z dimensions
   - The built-in vector variable `gl_NumWorkGroups` will be initialized with the contents of the num groups x, num groups y and num groups z parameters
   - The `local work size` in each dimension are specified at compile time using an `input layout qualifier` in one or more of the compute shaders attached to the program.
   - These parametes can be queried by standard GL commands.
---

- GLSL Preprocessor <sup>18/213, GLSLangSpec.4.50.pdf</sup>
  > There is a preprocessor that processes the source strings as part of the compilation process. Except as noted below, it behaves as the C++ standard preprocessor.
- comments <sup>24/213, GLSLangSpec.4.50.pdf</sup>
  > Comments are delimited by /* and */, or by // and a new line.
- Token & keywords & identifier <sup>25/213, GLSLangSpec.4.50.pdf</sup>

- Type & Variable <sup>30/213, GLSLangSpec.4.50.pdf</sup>
  > - All variables and functions must be **declared before being used**. Variable and function names are identifiers.
  > - There are no default types. All variable and function declarations must have a type and qualifiers(optional).
  > - User-defined types may be defined using **struct**.
  > - The GLSL is type safe. There are some **implicit conversions** between types.
  > - There are **NO** pointer types.
  > - Signed Integer Opaque Types,Unsigned Integer Opaque Types,Floating-Point Opaque Types,Transparent types.
  - How to define **Floating-point constants** <sup>37/213, GLSLangSpec.4.50.pdf</sup>
    > - When the suffix "lf" or "LF" is present, the literal has type double. Otherwise, the literal has type float.
    > - A leading unary minus sign (-) is interpreted as a unary operator and is not part of the floating-point constant.
  - Vector & Mat <sup>37/213, GLSLangSpec.4.50.pdf</sup>
    > - The first number in the type is the number of columns, the second is the number of rows.
    > - Initialization of matrix values is done with constructors in **column-major** order.
  - Opaque Type <sup>38/213, GLSLangSpec.4.50.pdf</sup>
    > - The opaque types declare variables that are **handles** to other objects accessed through built-in functions.
    > - A single opaque type declaration effectively declares two objects, the opaque handle itself and the object handled 
    > - There is room for both a **storage qualifier** and a **memory qualifier**. 
    > - The storage qualifier will qualify the opaque handle, the memory qualifier will qualify the object handled
    > - Opaque variables cannot be treated as l-values; hence cannot be used as `out` or `inout` parameter.
    > - Opaque variables cannot be assigned to.
    > - Opaque variables cannot be declared with an initializer.
  - Sampler & Image & Atomic Counter are Opaque Types <sup>38/213, GLSLangSpec.4.50.pdf</sup>
  - structure <sup>40/213, GLSLangSpec.4.50.pdf</sup>
    > - Structures must have at least one member declaration.
    > - Member declarators may contain precision qualifiers, but use of any other qualifier results in a compile error.
    > - Member types must be already defined , there are no forward references.
    > - A member declaration contains an initializer results in compile error.
    > - Member declarators can contain arrays. Such arrays must have a const size specified.
    > - Each level of structure has its own name space.
    > - Anonymous structures are not supported.
    > - Embedded structure definitions are not supported.
    > - Structures can be initialized at declaration time using constructors.
    - What is `difference between constuctor and initializer` ?
  - Array <sup>40/213, GLSLangSpec.4.50.pdf</sup>
    > - Variables of the same type can be aggregated into arrays by declaring a name followed by brackets ([]) enclosing an **optional size**. When an size is specified, it must be an integral constant expression greater than zero.
    > - The size of any array must be declared before passing it as an argument to a function.    
    > `vec4[2] a[3]; // size-3 array of size-2 array of vec4`    
    > `vec4[3][2] a; // size-3 array of size-2 array of vec4`    
    - Many other exaples need to read <sup>42/213, GLSLangSpec.4.50.pdf</sup>.
    > - Arrays know the number of elements they contain. This can be obtained by using the length method.
    > - The length method cannot be called on an array that has not yet been explicitly sized
    > - All arrays are inherently homogeneous; made of elements all having the same type and size, with one exception. The exception is a  `shader storage block`  having an unsized array as its last member.
  - Implicit Conversions <sup>44/213, GLSLangSpec.4.50.pdf</sup>
  - Initializers <sup>45/213, GLSLangSpec.4.50.pdf</sup>
    > The initializer is either an assignment-expression or a list of initializers enclosed in curly braces.    
    > - The assignment-expression is a normal expression except that a comma ( , ) outside parentheses is interpreted as the end of the initializer, not as the sequence operator.
    > - An assignment-expression in an initializer must be either the same type as the object it initializes or be a type that can be converted to the object's type according to section 4.1.10 "Implicit Conversions".
    > - an element in an initializer list can be a constructor.
    > - For examples, see page <sup>46/213, GLSLangSpec.4.50.pdf</sup>

- Compute Shader Inputs <sup>73/213, GLSLangSpec.4.50.pdf</sup>
  > - The `local_size_x, local_size_y, and local_size_z` qualifiers are used to declare a fixed local group size by the compute shader in the first, second, and third dimension, respectively. The default size in each dimension is 1.
  > - Example: `layout(local_size_x = 32, local_size_y = 32) in;`
  - a **compile-time error** results:
    > - If local group size of the shader in any dimension is greater than the maximum size supported by the implementation for that dimension.
    > - if such a layout qualifier is declared more than once in the same shader, all those declarations must set the same set of local workgroup sizes and set them to the same values; otherwise a compile-time error results
  - a **link-time error** results:   
    > - If multiple compute shaders attached to a single program object declare a fixed local group size, the declarations must be identical;otherwise a link-time error results.
    > - if a program object contains any compute shaders, at least one must contain an input layout qualifier specifying a fixed local group size for the program, or a link-time error will occur.


- Scoping <sup>47/213, GLSLangSpec.4.50.pdf</sup>
  > - The scope of a variable is determined by where it is declared. 
  > - If it is declared outside all function definitions, it has **global scope**, starts from where it is declared and persists to the end of the shader it is declared in.
  > - A function's parameter declarations and body together form a single scope nested in the global scope.
  > - **if statement**’s expression **does NOT** allow new variables to be declared, hence does not form a new scope.
  > - The body of a do-while loop introduces a new scope lasting only between the do and while (not including the while test expression)

- Storage Qualifiers <sup>50/213, GLSLangSpec.4.50.pdf</sup>
  - see summary list for overview.  **It affects the variable's linkage.**
  > - Not all combinations of qualification are allowed.
  - Default Storage Qualifier
    > - If no qualifier is present on a global variable, then the variable has **no linkage** to the application or shaders running on other pipeline stages. 
    > - For either global or local **unqualified** variables, the declaration will appear to allocate memory associated with the processor it targets. This variable will provide read/write access to this allocated memory.
  - Const Qualifier
    > - Named `compile-time` constants or read-only variables can be declared using the const qualifier.
    > - The const qualifier can be used with any of the `non-void transparent basic` data types, as well as with `structures and arrays` of these. 
    > - they must be initialized when declared.

- Memory Qualifiers <sup>99/213, GLSLangSpec.4.50.pdf</sup>
  > - Memory qualifiers are only supported in the declarations of image variables, buffer variables, and shader storage blocks; it is an error to use such qualifiers in any other declarations.
  > - Variables qualified with coherent, volatile, readonly, or writeonly may not be passed to functions whose formal parameters lack such qualifiers.
  - For details, see Memory Qualifiers list <sup>100/213, GLSLangSpec.4.50.pdf</sup>
  - coherent
    > - variables declared using the `coherent` qualifier are performed `coherently` with similar accesses from other shader invocations.
    > - when reading a variable declared as `coherent`, the values returned will reflect the results of previously completed writes performed by other shader invocations. 
    > - When writing a variable declared as `coherent`, the values written will be reflected in subsequent coherent reads performed by other shader invocations.
    > - variables declared as coherent are useful for communicating between shader invocations.
    > - using non-coherent accesses may result in higher performance.
  - volatile 
    > - variables declared using the `volatile`qualifier must treat the underlying memory as though it could be read or written at any point during shader execution by some source other than the executing shader invocation.
    > - When a `volatile ` variable is read, its value must be re-fetched from the underlying memory, **even if the shader invocation performing the read had previously fetched its value from the same memory. **
    > - When a volatile variable is written, its value must be written to the underlying memory, **even if the compiler can conclusively determine that its value will be overwritten by a subsequent write.**
    > - variables declared as `volatile `are automatically treated as `coherent`.
  - restrict 
    > - Memory accesses to image variables declared using the restrict qualifier may be compiled assuming that the variable used to perform the memory access is the only way to access the underlying memory using the shader stage in question.
    > - This allows the compiler to coalesce or reorder loads and stores using restrict-qualified image variables in ways that wouldn't be permitted for image variables not so qualified, because the compiler can assume that the underlying image won't be read or written by other code.
    > - Applications are responsible for ensuring that image memory referenced by variables qualified with restrict will not be referenced using other variables in the same scope.
  - readonly  <sup>101/213, GLSLangSpec.4.50.pdf</sup>
  - writeonly <sup>101/213, GLSLangSpec.4.50.pdf</sup>

## How-to
- [Install Mesa 17.2 on Ubuntu](https://www.omgubuntu.co.uk/2017/11/install-mesa-17-2-ubuntu)
- [command-that-can-show-opengl-version](https://askubuntu.com/questions/47062/what-is-terminal-command-that-can-show-opengl-version)

## Demo
- [OpenGL_Raytracing@github](https://github.com/StanEpp/OpenGL_Raytracing)
- [youtube demo](https://www.youtube.com/watch?v=ycSOnGzbNO4)
- [OpenGL Particle System](https://github.com/MauriceGit/Partikel_accelleration_on_GPU)

## Specs & Courses
- [GLSLangSpec.4.50 pdf](https://www.khronos.org/registry/OpenGL/specs/gl/GLSLangSpec.4.50.pdf)
- [glspec44.core pdf](https://www.khronos.org/registry/OpenGL/specs/gl/glspec44.core.pdf)
- [How to Use ComputeShader in OpenGL@OSU](https://www.khronos.org/assets/uploads/developers/library/2014-siggraph-bof/KITE-BOF_Aug14.pdf)