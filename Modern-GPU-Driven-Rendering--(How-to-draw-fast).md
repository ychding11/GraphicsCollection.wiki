This section is the summary and questions about the following documents.
- [s6138-christoph-kubisch-pierre-boudier-gpu-driven-rendering.pdf](http://on-demand.gputechconf.com/gtc/2016/presentation/s6138-christoph-kubisch-pierre-boudier-gpu-driven-rendering.pdf)
- [SG4117-OpenGL-Scene-Rendering-Techniques.pdf](http://on-demand.gputechconf.com/siggraph/2014/presentation/SG4117-OpenGL-Scene-Rendering-Techniques.pdf)

These are about geometry, no lighting and volumetric effects involved. Main Techniques used:
- draw call group, batch different part with same material together. no state changed, just draw calls. Something also known as consolidation.
- [glMultiDrawElements](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glMultiDrawElements.xhtml)
  - ~6x faster without state change.
  - same topology, large vB/IB, Same state(render pipe state including Shade program)
- ARB_vertex_attrib_binding, separates format and stream && NV_vertex_buffer_unified_memory uses buffer addresses
  - [NV_vertex_buffer_unified_memory.txt](https://www.khronos.org/registry/OpenGL/extensions/NV/NV_vertex_buffer_unified_memory.txt)
  - Is this available in Metal or D3D12 ?
- UNIFORM TO UBO TRANSITION, Changes to existing shaders are minimal, Group parameters by frequency
  - from single uniform variable to uniform buffer. Seems already done in D3D11.
  - [glNamedBufferData](https://manpages.debian.org/jessie/opengl-4-man-doc/glNamedBufferData.3G.en.html)
  - Good speedup over multiple glUniform calls.
  - Efficiency still dependent on size of uniform data.
- [glBufferSubData](https://www.khronos.org/opengl/wiki/GLAPI/glBufferSubData)
  - dynamic parameters as GL_UNIFORM_BUFFER
  - buffer size, offset, alignment
  - How Metal and D3D update dynamic parameters efficiently ?
- [glBindBufferRange](https://www.khronos.org/opengl/wiki/GLAPI/glBindBufferRange)
  - Upload static data once and bind subrange of buffer to target binding point. 
  - Avoid expensive CPU -> GPU copies for static data
  - How Metal and D3D handle this, for example lots of Meterial data in GPU. 
    - How to update this large buffer sparsely and efficiently? This is a very common problems. Does it have a common solution ?
- indexed, TBO/SSBO for large/random access data
  - [glVertexAttribI2i](https://www.khronos.org/opengl/wiki/GLAPI/glVertexAttrib) assign indices as vertex attribute.
  - For example, store matrix in SSBO, How to index it in VS correctly in Multi-Draw ?
- [glMultiDrawElementsIndirect](https://www.khronos.org/opengl/wiki/GLAPI/glMultiDrawElementsIndirect)
  - store array of drawcalls on GPU. multiple drawcalls by a single API. Each draw call have one following structure 
  - typedef  struct {
        uint  count;
        uint  instanceCount;
        uint  firstIndex;
        uint  baseVertex;
        uint  baseInstance;
    } DrawElementsIndirectCommand;
  - Can encode index info used by each drawcall into **baseInstance** of this struct. Then accessed by **gl_BaseInstanceARB** [ARB_shader_draw_parameters](https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_shader_draw_parameters.txt).
- **NV_BINDLESS_MULTIDRAW_INDIRECT**
  - more costly than regular MultiDrawIndirect. worth of doing so whend bigger than 500 triangles per drawcall.
  - [glMultiDrawElementsIndirectBindlessNV]() a flexible user-defined structure containing IB, VB and index associate with a drawcall. **It is possible to draw entire scene with a single API**.

Summarized as below:
- Less state change on GPU.
- Reducing CPU Transfer.
### Latency Hiding 
- [s6138-christoph-kubisch-pierre-boudier-gpu-driven-rendering.pdf](http://on-demand.gputechconf.com/gtc/2016/presentation/s6138-christoph-kubisch-pierre-boudier-gpu-driven-rendering.pdf)
- [S3466-Programming-Guidelines-GPU-Architecture.pdf](http://on-demand.gputechconf.com/gtc/2013/presentations/S3466-Programming-Guidelines-GPU-Architecture.pdf)

---
### Bindless Technology
This section is based on the following document.
- [S5135-Christoph-Kubisch-Pierre-Boudier.pdf](http://on-demand.gputechconf.com/gtc/2015/presentation/S5135-Christoph-Kubisch-Pierre-Boudier.pdf)
- [Bindless Technology](https://www.khronos.org/opengl/wiki/Bindless_Texture)
  - It gives a detailed discussion about NV's bindless texture extension. 
- [Bind or NOT Bind](https://mynameismjp.wordpress.com/2016/03/25/bindless-texturing-for-deferred-rendering-and-decals/)
  - It is an experimental framework to compare between bindless and conventional way.
  - It is available on [DeferredTexturing@github](https://github.com/TheRealMJP/DeferredTexturing), Compiled OK, Run OK.
- [approaching-zero-driver-overhead](https://www.slideshare.net/CassEveritt/approaching-zero-driver-overhead)

### GPU Driven Rendering
- [siggraph2015_combined_final_footer](http://advances.realtimerendering.com/s2015/aaltonenhaar_siggraph2015_combined_final_footer_220dpi.pdf)
- [Technical talk by Graham Wihlidal at GDC 2016](https://www.wihlidal.com/projects/fb-gdc16/)


<!--
- The driver convert API calls into a stream of GPU Command, Buffered in Push buffer.
- Push Buffer is dispatched by the driver, received by the HOST unit on GPU.
  - dispatch policy
- Host distributes GPU commands to the Front End (FE) unit
- FE first checks the validity of the command stream and then translates GPU Commands into GPU Bundles.
  - 3D Bundles are dispatched to PD.
- The Primitive Distributor (PD) unit is triggered by a Draw command in the method stream sent by FE.
  - PD fetches vertex indices of the geometric primitives and assembles into batches. unit of batch is dependent on HW.
  - Once a batch ready, PD sends it across the XBar to distribute it to one of the available Graphics Processing
Clusters (GPC).
- Inside each GPC, a Graphics Pipeline Manager (GPM) receives the vertex batches that were sent by PD.
- The GPM is responsible for dispatching each batch to one of the available Texture Processing Clusters (TPCs).

- After all the world-space shaders have been applied, the GPC sends the final ISBEs to the Viewport, Stream, Copy Out (VSC) sub-unit in PE to clip and cull triangles.
  - A triangle can be culled if it is outside the frustum, backfacing, or between the rasterization sampling grid.
- Primitives that survive are written to a Circular Buffer Entry (CBE) data structure. CBEs are then sent to
the WorldWork Distribution Crossbar (WWDX) unit to dispatch across the Crossbar (XBAR) bus for screen-space processing on an available SM.
  - WWDX identifies which tiles are covered by which primitives
- ScreenWork Distribution Crossbar (SWDX) unit retrieves the Circular Buffer Entry (CBE) packets and performs a number of binning and tiling steps in order to distribute the rasterization work in an API ordered stream.
  - The render target is divided into 16x16 regions of pixels called tiles. Tiles are assigned to GPCs.

- the Setup unit fetches the coordinate attributes from the CBE which calculates the edge equations of the triangle for the rasterizer.
- Coarse Raster (CRSTR) unit begins the process of identifying which pixels are touched by the primitive.
  - ZCull uses a conservative, approximate depth test at the tile granularity to reject entire tiles that fail Z or stencil tests.
  - the unit maintains its own low-resolution version of the depth buffer on-chip.
- Fine Raster (FRSTR) unit receives the pixel tiles and detects which individual samples are in fact covered.
  - How coverage data are stored in GPU ?

- The Pre-Raster Operation (preROP / PROP) unit receives the depth and coverage data from ZROP. 
  -If EarlyZ mode is enabled, PROP has to first send the pixel data to ZROP before sent to the SM for shading.
  - PROP sends all pixels to the SM for shading first and to ZROP for depth testing second.
- Visible fragments are processed as quads (2x2 pixels) by the SM.
  - multiple quads are batched together until they fill a warp
  - all threads executing the same Pixel/Fragment Shader
- Setup Triangle (STRI) unit in PE takes the edge equations and computes the full plane equations needed for attribute
interpolation.
  - plane equations are basic for attribute interpolation ?
- GPM collects the resulting pixel data and sends it back to PROP.
- In both ealy-Z and Late-Z cases, shaded pixels that pass the Z test are then sent to the Color Raster Operation Unit (CROP) for blending and color write.
- While every primitive runs through pipeline in order, hardware itself does not process consecutive primitives serially.
- In the end, only the Raster Output (ROP) subunits must be able to keep the original primitive ordering for all fragments that affect the same pixel in the framebuffer.
-  When either Tessellation or Geometry Shading are enabled, the world-space pipeline time slices between the socalled
Alpha and Beta phases.
-->
<!--
## Texture Unit in GPU
- Texture requests differ from regular memory requests in level of detail and filtering computations.
- The load/store operations can be broken down into three categories
  - linear global memory space, can cache in L1
  - special linear memory space known as thread local memory, cached safely on L1.
  - surface memory space, surface operations are uncached in the L1 to enable coherency between multiple texture units.
- Texture requests from the SM arrive in groups of 4 threads referred to as quads
  - For pixel shaders, the quad maps to a 2x2 grid of pixels. 
  - For all other shaders, the quad is merely 4 consecutive threads.
- Texture Unit intake rate matches tex2sm output rate.
- Texture requests from GCC 
  - All texture requests have an associated 32 bit data(20 bit texture header index,12 bit sampler header). bindless mode alows pack in SM.
  - So bindless texture is slower than original one ?
### Texture Input Stage (TEXIN)
- resolving the texture and sampler information for each texture read request
  - translating texture indices into more complex structures of data describing the texture or sampling operation.
    - Textures are described by structures called texture headers.
    - Sampling parameters are similarly described by sampler headers.
- serializing divergent texture read requests.
  - within a quad, texture requests that either reference different texture surfaces or request explicit gradients.
  - For example, a quad that has 3 threads reading from texture A and 1 thread reading from texture B would serialize into two quads, one that had all the threads requesting texture A enabled, and one that had only the thread requesting B enabled.
### Level of Detail Stage (LOD)
- LOD receives quads requesting texture data from a single texture and determines which mip levels of the texture to read.
  - For pixel shader, LOD uses implicit relationship of the threads of the quad being exactly one pixel apart to compute derivatives which, when combined with the size of the texture and the filtering mode, determine the proper levels.
    - The derivatives are simple finite differences between the adjoining threads.
  - For other shader, it ignores derivative calculation, as the threads have no defined spatial relationship from which to compute proper derivatives.
    - texture unit is restricted to using the texture instructions which explicitly set the LOD.
-->
