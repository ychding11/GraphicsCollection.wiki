# Storage Qualifiers 
  - see summary list for overview.  **It affects the variable's linkage.**  <sup>50/213, GLSLangSpec.4.50.pdf</sup>
  > - Not all combinations of qualification are allowed.

## input variable <sup>53/213, GLSLangSpec.4.50.pdf</sup>
- Shader input variables are declared with the storage qualifier **in**. They form the input interface between previous stages of the OpenGL pipeline and the declaring shader.
- Input variables must be declared at global scope. Values from the previous pipeline stage are copied into input variables at the beginning of shader execution. 
- It is a compile-time error to write to a variable declared as an input.

## Default Storage Qualifier
- If no qualifier is present on a global variable, then the variable has **no linkage** to the application or shaders running on other pipeline stages. 
- For either global or local **unqualified** variables, the declaration will appear to allocate memory associated with the processor it targets. This variable will provide read/write access to this allocated memory.

## Const Qualifier
- Named **`compile-time` constants** or read-only variables can be declared using the const qualifier.
- The const qualifier can be used with any of the `non-void transparent basic` data types, as well as with `structures and arrays` of these. 
- they **must be** initialized when declared.

## interface blocks <sup>60/213, GLSLangSpec.4.50.pdf</sup>
- **Input**, **output**, **uniform**, and **buffer** variable declarations can be grouped into **named interface blocks** to provide coarser granularity backing than is achievable with individual declarations.
- They can have an **optional instance name**, used in the shader to reference their members.
  > - An output block of one programmable stage is backed by a corresponding input block in the subsequent programmable stage.
  > - A uniform block is backed by the application with a buffer object.
  > - A block of buffer variables, called a **shader storage** block, is also backed by the application with a buffer object.
- syntax: `layout-qualifieropt interface-qualifier block-name { member-list } instance-nameopt ;`

## shared variable <sup>59/213, GLSLangSpec.4.50.pdf</sup>
- The shared qualifier is used to declare global variables that have storage shared between all work items compute shader local work group. 
- Variables declared as shared may **only be used in compute shaders**.
- Shared variables are **implicitly coherent**. writes to shared variables from one shader invocation will eventually be seen by other invocations within the same local work group. <sup>59/213, GLSLangSpec.4.50.pdf</sup>
- **Order of execution** with respect to reads and writes to the same shared variable by different invocations of a shader is **not defined**.
- In order to **achieve ordering with respect to reads and writes** to shared variables memory barriers must be employed using the barrier() function.

## buffer variable <sup>59/213, GLSLangSpec.4.50.pdf</sup>
- The buffer qualifier is used to declare **global variables** whose values are stored in the data store of a **buffer object** bound through the OpenGL API. 
- Buffer variable memory reads and writes within a single shader invocation are processed in order. However, the order of reads and writes performed in one invocation relative to those performed by another invocation is largely undefined.
- Buffer variables may be qualified with memory qualifiers affecting how the underlying memory is accessed.

## uniform variable <sup>56/213, GLSLangSpec.4.50.pdf</sup>
- The uniform qualifier is used to declare **global variables** whose values are the same across the entire
primitive being processed.
- All uniform variables are **read-only** and are initialized externally either at **link time** or **through the API**. 
- The **link-time initial value** is either the value of the variable's initializer, if present, or 0 if no initializer is present. 
- Opaque types **cannot have** initializers, or a compile-time error results.
- The uniform qualifier can be used with any of the basic data types, or when declaring a variable whose type is a structure, or an array of any of these.

- There is an **implementation dependent limit** on the amount of storage for uniforms that can be used for each type of shader and if this is exceeded it will cause a compile-time or link-time error.
- The number of **user-defined uniform variables** and the number of **built-in uniform variables** that are used within a shader are added together to determine whether available uniform storage has been exceeded.
- If multiple shaders are linked together, then they will share **a single global uniform name space**, including within a language as well as **across languages**.

# Layout Qualifier
- Declarations of layouts can only be made at global scope or block members.
- Its syntax definition <sup>56/213, GLSLangSpec.4.50.pdf</sup>
- the same **layoutqualifier-name** can occur **multiple times** within a layout qualifier or across multiple layout qualifiers in the same declaration. When the same layout-qualifier-name occurs multiple times, in a single declaration, the **last occurrence** overrides the former occurrence(s).

## Input Layout Qualifier
- Some input layout qualifiers apply to all shader languages and some apply only to specific languages.
- All shaders, **except** compute shaders, allow `location` layout qualifiers on input variable declarations, input block declarations, and input block member declarations.
- variables and block members (but not blocks) additionally allow the `component` layout qualifier.
- They have different meanings for **vertex shader** and **other type shaders**.
- Different shader type have different input layout qualifier.
  > - Additional input layout qualifier identifiers allowed for **tessellation evaluation** shaders.
  > - Additional layout qualifier identifiers for **geometry shader** inputs include **primitive identifiers** and an **invocation count** identifier.
  > - Additional fragment layout qualifier identifiers include the following for gl_FragCoord.<sup>72/213, GLSLangSpec.4.50.pdf</sup>
  > - Layout qualifier identifiers for **compute shader** inputs are the work-group size qualifiers 
  >   - **local_size_x, local_size_y, and local_size_z** qualifiers are used to declare a fixed local group size by the compute shader.
  >   - if a program object contains any compute shaders, at least one must contain an input layout qualifier specifying a fixed local group size for the program, or a link-time error will occur.

## Uniform and Shader Storage Block Layout Qualifiers <sup>83/213, GLSLangSpec.4.50.pdf</sup>
- Layout qualifiers can be used for **uniform and shader storage blocks**, but not for non-block uniform declarations.
> shared    
> packed   
> std140   
> std430   
> row_major   
> column_major   
> binding = integer-constant-expression    
> offset = integer-constant-expression   
> align = integer-constant-expression   


---
- The shader source is compiled to SASS using the GLSL compiler and assembled using SASSLib
- implement extensions to provide more visibility and control.
- this implementation has caveats and constraints that affect our support for GLSL in Compute Trace Library.