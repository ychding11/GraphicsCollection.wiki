# Storage Qualifiers 
  - see summary list for overview.  **It affects the variable's linkage.**  <sup>50/213, GLSLangSpec.4.50.pdf</sup>
  > - Not all combinations of qualification are allowed.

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

---
- The shader source is compiled to SASS using the GLSL compiler and assembled using SASSLib
- implement extensions to provide more visibility and control.
- this implementation has caveats and constraints that affect our support for GLSL in Compute Trace Library.