- There is `UnorderedAccessView ` in D3D11 Compute Shader. What's the corresponding type for OpenGL Compute Shader?
  - SSBO ?
  - Is there `Shader Resource View` concepts in OpenGL?
- [RWTexture2D](https://docs.microsoft.com/zh-cn/windows/desktop/direct3dhlsl/sm5-object-rwtexture2d) object is a UAV-type object
  - One Texture object can have multiple view(UAV, SRV) in D3D11. 
  - How does OpenGL handle this issue? **SSBO**? **UBO**? **Texture Object**?
- How does **3D Library** bind GPU Resources to a certain GPU Stage?
- How to copy multi-sampled resources in D3D11 and OpenGL?
  - How does D3D11 and OpenGL abstract multi-sampled Resources?
  - So multi-sampled Resource is much larger in DRAM compared with single-sampled resource with identical format?
  - How to handle the request which copy multiple-sampled resource into single sampled resource?
## Record for OpenGL
- **Buffer objects** contain a **data store** holding a fixed-sized allocation of GPU memory.
- A **buffer object** is created by binding a name returned by GenBuffers to a buffer target.
- `void GenBuffers( sizei n, uint *buffers )` returns n previously unused buffer object names in buffers.
- `void DeleteBuffers( sizei n, const uint *buffers )` buffers contains n names of buffer objects to be deleted. After a buffer object is deleted it has no contents, and its name is again unused.
- `void BindBuffer( enum target, uint buffer )` If the buffer object named buffer has not been previously bound, the GL creates a new state vector, initialized with a zero-sized memory buffer and comprising all the state and with the same initial values.
  - Buffer objects created by binding a name returned by GenBuffers to any of the valid targets are formally equivalent, but the GL may make different choices about **storage location** and **layout** based on the initial binding.
  - BindBuffer may also be used to bind an existing buffer object. If the bind is successful no change is made to the state of the newly bound buffer object, and any previous binding to target is broken.
  - For example:  ARRAY_BUFFER, ATOMIC_COUNTER_BUFFER, COPY_READ_BUFFER, SHADER_STORAGE_BUFFER, TEXTURE_BUFFER, UNIFORM_BUFFER, ELEMENT_ARRAY_BUFFER.
- Buffer objects may be created and bound to indexed targets. Only valid for buffer type: ATOMIC_COUNTER_BUFFER, SHADER_STORAGE_BUFFER, TRANSFORM_FEEDBACK_BUFFER or UNIFORM_BUFFER.
- `void BufferStorage( enum target, sizeiptr size, const void *data, bitfield flags )` The data store of a buffer object is created.
- `void BufferData( enum target, sizeiptr size, const void *data, enum usage )` A `mutable data store` may be allocated for a buffer object.
  - usage is provided as a performance hint only. The specified usage value does not constrain the actual usage pattern of the data store.


