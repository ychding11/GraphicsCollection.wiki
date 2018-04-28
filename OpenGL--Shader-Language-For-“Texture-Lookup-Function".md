# Notes about Texture in GLSL
- Texture lookup functions are available in all shading stages.
  > - Texture data can be stored by the GL as single-precision floating point, unsigned normalized integer, unsigned integer or signed integer data.
  > - If an integer sampler type is used, the result of a texture lookup is an ivec4. If an unsigned integer sampler type is used, the result of a texture lookup is a uvec4. If a floating-point sampler type is used, the result of a texture lookup is a vec4.
- **automatic level of detail** is computed only for fragment shaders.
- implicit level of detail  selection
  > - For a texture that is not mipmapped, the texture is used directly.
  > - If mipmapped and running in a fragment shader, the LOD computed by the implementation do the texture lookup.
  > - If mipmapped and running in a vertex shader, then the base texture is used.
- implicit derivatives
  > - Some texture functions (non-“Lod” and non-“Grad” versions) may require implicit derivatives.