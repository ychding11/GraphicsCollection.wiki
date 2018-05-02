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

---
- The shader source is compiled to SASS using the GLSL compiler and assembled using SASSLib
- implement extensions to provide more visibility and control.
- this implementation has caveats and constraints that affect our support for GLSL in Compute Trace Library.