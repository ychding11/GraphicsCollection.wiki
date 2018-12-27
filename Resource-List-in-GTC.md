
## Resources@GTC
- [Data Visualization-StateViewer@GTC2015](http://on-demand.gputechconf.com/gtc/2015/presentation/S5186-Rama-Hoetzlein.pdf)
- [Computational-Graphics-Research@GTC2012](http://on-demand.gputechconf.com/gtc/2012/presentations/S0609-Overview-of-Computational-Graphics-Research-at-NVIDIA.pdf)
- [cudaraster by Nvidia](https://code.google.com/p/cudaraster/)
- [Real-Time-Voxel-Based-Global-Illumination@GTC2014](http://on-demand.gputechconf.com/siggraph/2014/presentation/SG4114-Practical-Real-Time-Voxel-Based-Global-Illumination-Current-GPUs.pdf)
- [infinite-resolution-texute@GTC2016](http://on-demand.gputechconf.com/siggraph/2016/presentation/sig1604-alexander-reshetov-textures-infinite-resolution-image.pdf)
- [MDL@GTC2014](http://on-demand.gputechconf.com/siggraph/2014/presentation/SG4115-Sharing-Physically-Based-Materials-between-Renderers-MDL.pdf)
- [HDR Rendering@2016](http://on-demand.gputechconf.com/siggraph/2016/presentation/sig1611-thomas-true-high-dynamic-range-rendering-displays.pdf)
- [NVIDIA-GRID-Virtual-GPU@GTC](http://on-demand.gputechconf.com/siggraph/2014/presentation/SG4119-Delivering-High-Performance-Remote-Graphics-NVIDIA-GRID-Virtual-GPU.pdf)
## [Open-GPU-4.3@GTC](http://developer.download.nvidia.com/GTC/PDF/GTC2012/PresentationPDF/SS104-Open-GPU-Utility-ToolkitGL.pdf)
- include a history of OpenGL development

---
## [nvidia-opengl-in-2016@GTC2016](http://on-demand.gputechconf.com/siggraph/2016/presentation/sig1609-kilgard-jeffrey-keil-nvidia-opengl-in-2016.pdf)
- "pass-through" geometry shader, duplicate primitive according to viewport mask. 
- slide "viewport array visualized" is very impressive.
- Layer Rendering always needs "geometry shader" to tag  gl_Layer for primitive ? Not always true with extensions.
  -  gl_Layer is must required to use as an index of texture array.
- Render a CubeMap by a single pass with  NV_viewport_swizzle.

