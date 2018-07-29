## DX11 Tessellation

- The domain shader is **run once per vertex** and calculates the final vertex's position and attributes.
  - It receives the **UVW** from the fixed function tessellator, `SV_DomainLocation`.
  - It receives the **control point outputs** from the hull shader.
- In DirectX 11 Tessellation pipeline, it's domain shader's responsibility to calculate final attribute of each vertex.
  - SV_POSITION
  - Other vertex attributes
