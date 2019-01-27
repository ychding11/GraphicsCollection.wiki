- **Resouce** and **Resource View** in D3D to handle a resource for different use.
  - For example, **UAV** and **SRV**.  SSBO ?
  - How does OpenGL support this flexibility Both in API and shading language ?  For Example [RWTexture2D](https://docs.microsoft.com/zh-cn/windows/desktop/direct3dhlsl/sm5-object-rwtexture2d) object is a UAV-type object in HLSL.
  - One Texture object can have multiple view(UAV, SRV) in D3D11. 
- How does **Graphic API** bind GPU Resources to a certain GPU Stage ? I mean the **Resource Binding Model** difference.
- How to copy multi-sampled resources in D3D11 and OpenGL?
  - How does D3D and OpenGL represent multi-sampled Resources ? I mean how to create and manipulate  the resource.
  - Multi-sampled Resource is much larger in DRAM compared with single-sampled resource with the same format ?
  - How to copy multiple sampled resource into single sampled resource ? Who is responsible for resolving Multi-sampled Texture, Graphics API or Programmer ?
# Vertex Stage
## Vertex Format & Buffer storage
- OpenGL uses VAO to Handle vertex format and its attribute buffer. Read [Vertex_Specification@khronos.org](https://www.khronos.org/opengl/wiki/Vertex_Specification) for details.

## Record for OpenGL FrameBuffer Object
- How to understand the GL context is bound to the **default framebuffer** ?
  - window-system provides default framebuffer. 
  - The storage, dimensions, allocation, format of images attached to framebuffer are managed by the window system.
  - Application-created framebuffer objects can be used instead of the default framebuffer.
- The GL supports copying the rendered contents of the framebuffer into the images of a texture object.
- The GL supports rendering directly into the images of a texture object.
  - `void FramebufferTexture( enum target, enum attachment, uint texture, int level );`
  - Framebuffer attachment points:
    - COLOR_ATTACHMENTi
    - DEPTH_ATTACHMENT
    - STENCIL_ATTACHMENT
    - DEPTH_STENCIL_ATTACHMENT 
- The GL can control the color buffers into which each of the fragment color values is written.

## Record for OpenGL Buffer Ojbect
- **Buffer objects** contain a **data store** holding a fixed-sized allocation of GPU memory.
  - A **buffer object** is created by binding a name returned by `GenBuffers` to a buffer target.
  - Buffer objects created by binding a name returned by `GenBuffers` to any of the valid targets are formally equivalent, but the GL may make different choices about **storage location** and **layout** based on the initial binding.
  - `void GenBuffers( sizei n, uint *buffers )` returns n previously unused buffer object names.
  - `void DeleteBuffers( sizei n, const uint *buffers )` 
    - buffers contains n names of buffer objects to be deleted. 
    - After a buffer object is deleted it has no contents, and its name is again unused.
  - `void BindBuffer( enum target, uint buffer )` 
    - If the buffer object named buffer has not been previously bound, the GL creates a new state vector, initialized with a zero-sized memory buffer and comprising all the state and with the same initial values.
    - `BindBuffer` may also be used to bind an existing buffer object. If the bind is successful no change is made to the state of the newly bound buffer object, and any previous binding to target is broken.
    - For example:  ARRAY_BUFFER, ATOMIC_COUNTER_BUFFER, COPY_READ_BUFFER, SHADER_STORAGE_BUFFER, TEXTURE_BUFFER, UNIFORM_BUFFER, ELEMENT_ARRAY_BUFFER.
- Buffer objects may be created and bound to indexed targets. Only valid for buffer type: ATOMIC_COUNTER_BUFFER, SHADER_STORAGE_BUFFER, TRANSFORM_FEEDBACK_BUFFER or UNIFORM_BUFFER.
- `void BufferStorage( enum target, sizeiptr size, const void *data, bitfield flags )` The data store of a buffer object is created. <sup>59, 81/784, glspec44.core.pdf</sup>
  - Such a data store may not be re-allocated through further calls to BufferStorage or BufferData.
  - data specifies the address in client memory of the data that should be used to initialize the buffer’s data store. If data is NULL, the data store of the buffer is created, but contains undefined data.
  - flags is the bitwise OR of flags describing the intended usage of the buffer object’s data store by the application
    - DYNAMIC_STORAGE_BIT The contents of the data store may be updated after creation through calls to BufferSubData.
    - MAP_READ_BIT The data store may be mapped by the client for read access
    - MAP_WRITE_BIT The data store may be mapped by the client for write access
- `void BufferData( enum target, sizeiptr size, const void *data, enum usage )` A **mutable data store** may be allocated for a buffer object.
  - usage is provided as a performance hint only. The specified usage value does not constrain the actual usage pattern of the data store.

## Record for OpenGL Texture Ojbect
- Textures in GL are represented by named objects. The name space for texture objects is the unsigned integers, with zero reserved by the GL to represent the default texture object.
- A new texture object is created by binding an unused name to one of fllowing texture targets.
  - TEXTURE_1D, TEXTURE_2D, TEXTURE_3D, TEXTURE_1D_ARRAY, TEXTURE_2D_ARRAY, TEXTURE_RECTANGLE, TEXTURE_BUFFER, TEXTURE_CUBE_MAP, TEXTURE_CUBE_MAP_ARRAY, TEXTURE_2D_MULTISAMPLE, and TEXTURE_2D_MULTISAMPLE_ARRAY
- `void GenTextures( sizei n, uint *textures )` returns n previously unused texture names in textures. These names are marked as used, for the purposes of GenTextures only, but they acquire texture state and a dimensionality only when they are first bound. The new texture object bound to target is, and remains a texture of the dimensionality and type specified by target until it is deleted.
- `void BindTextures( uint first, sizei count, const uint *textures )` binds count existing texture objects to texture image units numbered first through first + count - 1. If textures is not NULL, it specifies an array of count values, each of which must be zero or the name of an existing texture object.
- **void BindTexture( enum target, uint texture )** with target set to the desired texture target and texture set to the unused name. The resulting texture object is a new state vector, comprising all the state and with the same initial values.

- `void ActiveTexture( enum texture )` specifies the active texture unit selector. 
  - The selector may be queried by calling GetIntegerv with pname set to ACTIVE_TEXTURE.
  - The active texture unit selector selects the **texture image unit** accessed by commands involving texture image processing. Such commands include TexParameter, TexImage, BindTexture, and queries of all such state.
  - Each texture image unit consists of all the texture state.

- The contents of a texture may be made available for shaders to **read and write** by binding the texture to one of a collection of image units. Unlike texture image units, image units do not have a separate attachment for each texture target texture. each image unit may have only one texture bound at a time.<sup>258, 280/784, glspec44.core.pdf</sup>
  - `void BindImageTexture( uint unit, uint texture, int level, boolean layered, int layer, enum access, enum format )`
  - unit identifies the image unit, texture is the name of the texture, and level selects a single level of the texture. 
  - **If texture is zero, any texture currently bound to image unit unit is unbound**.
  - format specifies the format that the elements of the image will be treated.
  - access specifies whether the texture bound to the image will be treated as READ_ONLY, WRITE_ONLY, or READ_WRITE.

- A **buffer texture** is similar to a one-dimensional texture. However, unlike other texture types, a buffer object is 
 attached to a buffer texture and the texel array is taken from thatbuffer object’s data store.
  - Buffer textures do not have multiple image levels, only a single data store is available.
  - `void TexBufferRange( enum target, enum internalformat, uint buffer, intptr offset, sizeiptr size )` attaches the range of the storage for the buffer object named buffer for size units, starting at offset to the active buffer texture, and specifies an internal format for the texel array found in the range of the attached buffer object.
  - `void TexBuffer( enum target, enum internalformat, uint buffer )`
