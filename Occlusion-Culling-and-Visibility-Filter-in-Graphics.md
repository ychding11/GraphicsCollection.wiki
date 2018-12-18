## Occlusion Culling
It is to avoid drawing invisible triangles due to being occluded by other solid geometry. There are several methods to do that.
### CPU Based Method(software rasterisation)
- Example: [software-occlusion-culling sample code by intel](https://software.intel.com/en-us/articles/software-occlusion-culling)
  - It decides which props will be occluded by big occluders like walls by software rasterisation.
  - CPU is much slower than GPU in rasterizer. Does this have high efficiency ?
  - How does it know which is occludee and which is occluder ? in primitive levle ? in object level ? So this method is much suitable for some scene, but not for others ?
  - Does it have impact on scene management, say, make it more complicated ?

### GPU Computing Based Occlusion Culling
- Example in this [blog](https://interplayoflight.wordpress.com/2017/11/15/experiments-in-gpu-based-occlusion-culling/)
  - It is Compute Shader based. It is Hi-Z Occlusion Buffer based.
  - Render the depth of all main occluders(walls in this example) to a texture called occlusion buffer. 
    - Buffer resolution depends on application.
    - The way to generate mip-map of Occlusion buffer depends on application.
      - Maybe by max operation, maybe by min operation.
      - It is to improve performance.
      - How to determine mip-map level at run time ? Is it reasonable ?
    - To do occlusion on GPU by compute shader.
  - If Hi-Z occlusion buffer is ready, we can do occlusion test in Compute shader.
    - It converts each AABB into NDC and generate a closest quad.
    - Then it compare with Hi-Z Buffer to determine visibility.
    - The input of Compute Shader is a list of AABB of each object.
    - The Compute Shader outputs attributes of test-passed objects.

### GPU Based Occlusion Query
  - It is in draw call level. It would double draw calls.
    - which granularity draw call based ?
  - It cannot cannot tell instances when using instanced draw calls
  - It needs to read query result from GPU back, **bottlenecks**.
  - **popping** for fast moving objects and camera because query is done in previous frame.
  - [hierarchy structure](https://developer.nvidia.com/gpugems/GPUGems2/gpugems2_chapter06.html) can improve performance.
    - exploit coherency of time and spatial
  - [Hi-Z Map](http://www.chrisoat.com/papers/Oat-Tatarchuk-Froblins-Siggraph2008.pdf) can improve performance
    - avoids rasterization of the object(character in paper) under testing. Read details in paper.
    - can test instance one by one
    - still need to read result back from GPU
## Visibility Buffer(Topics and Reference)
- [Visibility Buffer](http://jcgt.org/published/0002/02/04/)
- [triangle visibility buffer](https://diaryofagraphicsprogrammer.blogspot.com/2018/03/triangle-visibility-buffer.html)
  - visibility buffer use much less memory compared with G-Buffer. So It reduces bandwidth.
  - It takes long time to access triangle data. There are so many triangles in scene.
  - It uses D3D12 and lets GPU to determine visibility. Is it possible to do it by D3D11 ? What GPU can filter by Computer Shader includes:
    - Aegenerate Ariangle, That is a triangle becomes a line.
    - Small Primitive Culling. Bounding Box of Triangle overlap none of sample point. It is done in screen space.
    - Back-facing Triangles.
    - Near Plane Clipping. All vertex are in front of near plane.
    - Frustum Culling. It is done in adjusted NDC space.
    - Multi-View Triangle Removal. Triangle survives only at least is visible in one view.
- [GPU-Driven Rendering](http://advances.realtimerendering.com/s2015/aaltonenhaar_siggraph2015_combined_final_footer_220dpi.pdf)
  - GPU controls what objects are actually rendered
  - GPU calculates visibility, avoid GPU-CPU round-trip. in which granularity ?
- [GPU-side characters management](http://www.chrisoat.com/papers/Oat-Tatarchuk-Froblins-Siggraph2008.pdf)
  - **GPU simulation, CPU management, need to read back from GPU, bottlenecks**.
  - **View Frustum Culling** by GS
  - Render all occluders prior to rendering characters, such as mountains, trees, clouds.
    - we can know which one would be occluder in game.
- [culling-visibilityculling in UE4](http://timhobsonue4.snappages.com/culling-visibilityculling.htm)
  - distance culling
  - hardware occlusion query
 - [gpugems2_chapter06 CHC](https://developer.nvidia.com/gpugems/GPUGems2/gpugems2_chapter06.html)
 - [experiments-in-gpu-based-occlusion-culling](https://interplayoflight.wordpress.com/2017/11/15/experiments-in-gpu-based-occlusion-culling/)
 - [culling-visibilityculling in UE4](http://timhobsonue4.snappages.com/culling-visibilityculling.htm)
 - [software-occlusion-culling](https://software.intel.com/en-us/articles/software-occlusion-culling)