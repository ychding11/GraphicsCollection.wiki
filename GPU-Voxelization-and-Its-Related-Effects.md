## GLOBAL ILLUMINATION
- How to handle dynamic scene at real time ?
- How to handle Compute power constraint to make it "Real Time" ?
- How to make it "Physically real" ?
- There are well established **off-line solutions** for accurate global-illumination computation such as **path tracing**, or **photon mapping** . They cannot  achieve real-time performance even with optimizations.
- Fast, but memory-intensive **relighting** for **static scenes** is possible, but involves a slow preprocessing step.
- **Anti-radiance** allows us to deal with visibility indirectly by shooting negative light, and reaches interactive rates for a few thousand triangles.
- To achieve higher framerates, the **light transport** is often discretized.
  - The bounced direct light is computed via a set of **virtual point lights(VPL)**.
  - For each such VPL, a shadow map is computed, which is often costly.
    - Laine et al.proposed to reuse the shadow maps in static scenes. While this approach is very elegant, fast light movement and complex scene geometry can affect the reuse ratio. 
    - Walter et al. use lightcuts to cluster VPLs hierarchically for each pixel
    - Hasan et al. push this idea further to include coarsely sampled visibility relationships. 
    - a costly computation of shadow maps cannot be avoided and does not result in real-time performance.
 
## GPU Voxelization   
### Voxel Representation
According to [basics-of-gpu-voxelization@developer.nvidia.com](https://developer.nvidia.com/content/basics-gpu-voxelization), Positive of Voxel Representation is summarized as following.
- A voxel representation has **spatial data** as opposed to conventional rasterization which just has depth value.
- A voxelized scene can be easily traversed spatially. It enables rendering techniques requiring spatial data such as **indirect illumination**, **ambient occlusion** and **volumetric light shafts**. 
- It is also possible to utilize voxel information to make other effects. 
- For any ideas which could make use of coarse **spatially organized information** of a scene, voxel representation is worth considering.

### Visualize Vexel 
This [post](http://www.alexandre-pestana.com/voxel-visualization-using-drawindexedinstancedindirect/) is a good material to read. It uses **DrawIndexedInstanced()** to visualize all "non-empty" voxel by a single draw call. So it can also be regarded as an usage demo for **DrawIndexedInstanced()**.
- Create D3D11 buffer with flag **D3D11_RESOURCE_MISC_DRAWINDIRECT_ARGS**.
- Create a UAV for *draw indirect argument buffer*, in order to access it in Compute Shader.
  - Compute Shader update *draw indirect argument buffer* by atomic add *InterlockedAdd()*. 
  - Compute Shader generate per-instance data. 
- After Compute Shader finished, Draw all instances by a single "indirect draw call".
- Indirect Draw Arguments need to be updated in Compute Shader
```
struct DrawArgs
{
   uint IndexCountPerInstance;
   uint InstanceCount;
   uint StartIndexLocation;
   int BaseVertexLocation;
   uint StartInstanceLocation;
};
```

# Note about "Interactive Indirect Illumination Using Voxel Cone Tracing"
  Indirect illumination is an important element for realistic rendering. But it is expensive and it highly dependent on the complexity of the scene and that of the BRDF of surfaces.
- Two Elements of the algorithms:
  - hierarchical voxel octree representation generated and updated on the fly from a regular scene mesh 
  - approximate voxel cone tracing that allows for a fast estimation of the visibility and incoming energy
- Additional positive property of the algorithms:
  - an almost scene-independent performance
  - octree-voxelization scheme can handle mplex scenes with dynamic content
  - voxel cone tracing can efficiently estimate Ambient Occlusion
  - avoids costly precomputation steps
  - not restricted to low-frequency illumination     
## overview
- The core of approach is built upon a **pre-filtered hierarchical voxel representation** of the scene geometry. 
- The representation is stored on the GPU in the form of **a dynamic sparse voxel octree**.
- **Voxel cone tracing** use the representation to quickly **estimate visibility and integrate incoming indirect energy** splatted in the structure from the light sources.
- It is a new **real-time mesh voxelization** and **octree building** and **filtering algorithm** that efficiently exploits the GPU rasterization pipeline to handle fully **dynamic scenes**.
  - This octree representation is built once for the static part of the scene, and then updated interactively with moving objects or dynamic modifications.
### contribution of paper
- An adaptive scene representation independent of the **mesh complexity** together with a fast **GPU-based mesh voxelization** and **octree-building** algorithm.
- An efficient splatting scheme to **inject and filter** incoming radiance information into our **voxel structure**.
- An efficient approximate cone-tracing integration.
### Alogrithm Summary
1. In first step, inject incoming radiance(energy and direction) from dynamic light sources into the leaves of the sparse voxel octree hierarchy.
   - This is done by rasterizing the scene from all light sources and splatting a photon for each visible surface fragment.
1. In a second step, filter the incoming radiance values into the higher levels of the octree (mipmap)
   - How to fileter?
   - Filter what?
   - Why Filter?
1. Finally, render the scene from the camera.
   - For each visible surface fragment, we combine the direct and indirect illumination. 
   - We employ an approximate cone tracing to perform a final gathering.
     - sending out a few cones **over the hemisphere** to collect illumination distributed in the octree.
     - Typically for Phong-like BRDFs, a few large cones (~5) estimate the **diffuse energy** coming from the scene
     - A tight cone in the reflected direction with respect to the viewpoint captures the **specular component**.
     - The aperture of the **specular cone** is derived from the **specular exponent** of the material, allowing to
efficiently compute glossy reflections.
### Hierarchical Voxel Structure
- A hierarchical structure allows us to **avoid** using the actual geometric mesh and leads to indirect illumination in arbitrary scenes at an almost **geometry-independent** cost.
- It is possible to improve precision near observer and to abstract energy and occupancy information farther away by this structure. 
- Hierarchical Structure Property
  - The root node of the tree represents the entire scene. 
  - Its children each represent an eighth of the parent’s volume and so forth. 
  - This structure allows to query filtered scene information(energy intensity, direction, occlusion, and local
normal distribution functions - NDFs) with increasing precision by descending the tree hierarchy. 
### How to quickly voxelize arbitrary triangle-based scene
- exploits the GPU rasterization pipeline
- fast enough to be performed in each frame to handle fully dynamic scenes
 
- In many scenes, large parts of the environment are usually static or updated locally upon user interaction.
  - most updates are restricted and only applied when needed
  - fully-dynamic objects need a perframe voxelization.
- Both semi-static and fully dynamic objects are stored in the **same octree structure** for an easy traversal and a unified filtering. 
- A time-stamp mechanism is used to differentiate both types
- structure construction algorithm performs in two steps: octree building and MIPmapping of the values.

- We first create the octree structure itself by using the GPU rasterization pipeline. 
  - rasterize the mesh three times, along the three axis of the scene
  - a viewport resolution set resolution of the maximum level of subdivision of the octree
- disabling the depth test to prevent early culling
  - we generate at least one fragment shader thread for each potentially-existing leaf node in the tree. 
  - Each thread traverse the octree from top-to-bottom and directly subdivide it when needed. 
  - Once the correct leaf node is found the surface attributes (texture color,normal,material) are written.

---
## Resources
- [basics-of-gpu-voxelization@developer.nvidia.com](https://developer.nvidia.com/content/basics-gpu-voxelization)
- [vxgi@developer.nvidia.com](https://developer.nvidia.com/vxgi)
- [shadowworks@developer.nvidia.com](https://developer.nvidia.com/shadowworks)
- [Voxel Global Illumination@machinezero.github.io](http://machinezero.github.io/)
- [Voxel-Based-Global-Illumination@GTC2014](http://on-demand.gputechconf.com/siggraph/2014/presentation/SG4114-Practical-Real-Time-Voxel-Based-Global-Illumination-Current-GPUs.pdf)
- [voxelization-using-gpu-hardware-rasterizer](http://www.alexandre-pestana.com/voxelization-using-gpu-hardware-rasterizer/)
- [Voxel Cone Tracing Global Illumination in OpenGL 4.3@geeks3d.com](http://www.geeks3d.com/20121214/voxel-cone-tracing-global-illumination-in-opengl-4-3/)
- [implementing-voxel-cone-tracing@simon's tech blog](http://simonstechblog.blogspot.com/2013/01/implementing-voxel-cone-tracing.html)
- [Voxel-Cone-Tracing-1@github.com](https://github.com/RobertBeckebans/Voxel-Cone-Tracing-1)
- [Interactive Indirect Illumination Using Voxel Cone Tracing, pdf](http://maverick.inria.fr/Publications/2011/CNSGE11b/GIVoxels-pg2011-authors.pdf)