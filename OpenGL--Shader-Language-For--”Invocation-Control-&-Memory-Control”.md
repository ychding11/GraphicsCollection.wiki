## function `barrier()` <sup>194/213, GLSLangSpec.4.50.pdf</sup>
- The shader invocation control function is available only in **tessellation control shaders** and **compute shaders**.
- It is used to control the relative execution order of multiple shader invocations.
  > - For **any given** static instance of barrier(), **all invocations** for a single work group must enter it before any will continue beyond it.
- The function **barrier()** provides a **partially defined** order of execution between shader invocations.
  > - This ensures that values written by one invocation prior to a given static instance of barrier() can be safely
read by other invocations after their call to the same static instance barrier().
- It is the **author's responsibility** to ensure barrier() only exists **inside uniform flow control**. Otherwise, some shader invocations will **stall indefinitely**, waiting for a barrier that is never reached by other invocations.

## memory control <sup>195/213, GLSLangSpec.4.50.pdf</sup>
- The order of reads and writes within a single shader invocation is well-defined.
- The relative order of reads and writes to a single shared memory address from multiple separate shader invocations is largely undefined. 
- The order of memory accesses performed by one shader invocation, as observed by other shader invocations, is also largely undefined but can be controlled through **memory control functions**.

- When called, these functions will **wait for the completion of all reads and writes** previously performed by the caller that access selected variable types, and then return with no other effect.
  > - `memoryBarrierAtomicCounter(), memoryBarrierBuffer(),memoryBarrierImage(), and memoryBarrierShared()` wait for the completion of accesses to **atomic counter, buffer, image, and shared variables**, respectively.
  > - `memoryBarrier() and groupMemoryBarrier()` wait for the completion of accesses to all of the above variable types.
  > - When using the function `groupMemoryBarrier() or memoryBarrierShared()`, this ordering guarantee applies only to other shader invocations in the **same** compute shader work group;