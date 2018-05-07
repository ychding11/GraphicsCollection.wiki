## function `barrier()`
- The shader invocation control function is available only in **tessellation control shaders** and** compute shaders**.
- It is used to control the relative execution order of multiple shader invocations.
  > - For **any given** static instance of barrier(), **all invocations** for a single work group must enter it before any will continue beyond it.
- The function **barrier()** provides a **partially defined** order of execution between shader invocations.
  > - This ensures that values written by one invocation prior to a given static instance of barrier() can be safely
read by other invocations after their call to the same static instance barrier().
- it is the **author's responsibility** to ensure barrier() only exists **inside uniform flow control**. Otherwise, some shader invocations will **stall indefinitely**, waiting for a barrier that is never reached by other invocations.