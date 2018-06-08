## GLOBAL ILLUMINATION
- How to handle dynamic scene in real time?
- How to handle Compute power constraint to make it "Real Time" ?
- How to make it "Physically real" ?

## voxel representation
According to [basics-of-gpu-voxelization@developer.nvidia.com](https://developer.nvidia.com/content/basics-gpu-voxelization)
- A voxel representation of a scene has **spatial data** as opposed to the conventional rasterization which just has depth value.
- A voxelized scene can be easily traversed spatially which enables rendering techniques requiring spatial data such as **indirect illumination**, more convincing **ambient occlusion** and **volumetric light shafts**. 
- It is also possible to utilize voxel information to make other decisions. 
- For any ideas which could make use of coarse **spatially organized information** of a scene, voxel representation is worth considering.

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