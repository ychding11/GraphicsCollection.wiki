## interface blocks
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