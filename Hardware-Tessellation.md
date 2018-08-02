## DX11 Tessellation
- The domain shader **runs once per vertex** and calculates final vertex's position & attributes.
  - It receives the **UVW** from the fixed function tessellator, `SV_DomainLocation`.
  - It receives the **control point outputs** from the hull shader.
- Hull Shader need to calcualte the tessellation factor perpatch
  - SV_TessFactor
  - SV_InsideTessFactor
- How does HW Tessellator work ?
  - How to insert new vertex and keep topology ?
- In DirectX 11 Tessellation pipeline
  - It's domain shader's responsibility to calculate final attribute of each vertex.
    - SV_POSITION
    - Other vertex attributes

## Materials about Param Surface & HW Tessellator
- [spline_surfaces_subdivision](https://mycourses.aalto.fi/pluginfile.php/360229/mod_resource/content/1/03_spline_surfaces_subdivision.pdf)
- [Direct3D-11-In-Depth-Tutorial](https://www.gdcvault.com/play/1012740/Direct3D-11-In-Depth-Tutorial)
- [gtc2010](https://www.nvidia.com/content/gtc-2010/pdfs/2129_gtc2010.pdf)
- [surface@stanford](https://graphics.stanford.edu/courses/cs348a-09-fall/Handouts/surfaces8.pdf)
- [T-Spline@autodesk](http://aucache.autodesk.com/au2016/sessionsFiles/17798/11277/handout_17798_PD17798-Lobos-AU2016.pdf)
- [GDC2011EpicNVIDIAComposite](https://www.nvidia.com/content/PDF/GDC2011/GDC2011EpicNVIDIAComposite.pdf)
- [Cutman-clark](http://twvideo01.ubm-us.net/o1/vault/GDC2014/Presentations/Brainerd_Wade_Tessellation_in_Call.pdf)