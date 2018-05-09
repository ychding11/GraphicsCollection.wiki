## Compute Shader Built-in Variables </sup><sup>
- `gl_NumWorkGroups` is a compute-shader `input variable` containing the total number of global work items in each dimension of the work group that will execute the compute shader. 
  - Its content is equal to the values specified in the `num_groups_x, num_groups_y, and num_groups_z` parameters passed to the `DispatchCompute` API entry point.

- `gl_WorkGroupSize` is a compute-shader `constant` containing the local work-group size of the shader. 
  - The size of the work group in the X, Y, and Z dimensions is stored in the x, y, and z components.
  - `gl_WorkGroupSize` will match those specified in the required `local_size_x, local_size_y, and local_size_z` layout qualifiers for the current shader. 
  - This is a constant so that it can be used to size arrays of memory that can be shared within the local work group.
  - It is a compile-time error to use gl_WorkGroupSize in a shader that does not declare a fixed local group size, or
before that shader has declared a fixed local group size, using `local_size_x, local_size_y, and local_size_z`.

- `gl_WorkGroupID` is a compute-shader `input variable` containing the three dimensional index of the global work group that the current invocation is executing in. 
  - The possible values range across the parameters passed into `DispatchCompute`,  from (0, 0, 0) to (gl_NumWorkGroups.x - 1, gl_NumWorkGroups.y - 1, gl_NumWorkGroups.z -1).

- `gl_LocalInvocationID` is a compute-shader input variable containing the three dimensional index of the local work group within the global work group that the current invocation is executing in. 
  - The possible values for this variable range across the local work group size, (0,0,0) to (gl_WorkGroupSize.x - 1, gl_WorkGroupSize.y - 1, gl_WorkGroupSize.z - 1).

- `gl_GlobalInvocationID` is a compute shader input variable containing the global index of the current work item. This value uniquely identifies this invocation from all other invocations across all local and global work groups initiated by the current `DispatchCompute `call. 
  - `gl_GlobalInvocationID = gl_WorkGroupID * gl_WorkGroupSize + gl_LocalInvocationID;`
- `gl_LocalInvocationIndex `is a compute shader input variable that contains the onedimensional representation of the `gl_LocalInvocationID`.
  > - `gl_LocalInvocationIndex = gl_LocalInvocationID.z * gl_WorkGroupSize.x * gl_WorkGroupSize.y + gl_LocalInvocationID.y * gl_WorkGroupSize.x + gl_LocalInvocationID.x;`
