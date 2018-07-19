# Notes about Texture in GLSL
- Texture lookup functions are available in all shading stages.<sup>168/213, GLSLangSpec.4.50.pdf</sup>
  > - Texture data can be stored by the GL as single-precision floating point, unsigned normalized integer, unsigned integer or signed integer data.
  > - If an integer sampler type is used, the result of a texture lookup is an ivec4. If an unsigned integer sampler type is used, the result of a texture lookup is a uvec4. If a floating-point sampler type is used, the result of a texture lookup is a vec4.
  - **automatic level of detail** is computed only for fragment shaders.
  - implicit level of detail  selection
  > - For a texture that is not mipmapped, the texture is used directly.
  > - If mipmapped and running in a fragment shader, the LOD computed by the implementation do the texture lookup.
  > - If mipmapped and running in a vertex shader, then the base texture is used.
  - implicit derivatives
    > - Some texture functions (non-“Lod” and non-“Grad” versions) may require implicit derivatives.
- Texture Gather Functions <sup>178/213, GLSLangSpec.4.50.pdf</sup>
  > - The texture gather functions take components of a single floating-point vector operand as a texture coordinate, determine a set of four texels to sample from the base level of detail of the specified texture image, and return one component from each texel in a four-component result vector.
  > - When performing a texture gather operation, the minification and magnification filters are ignored, and the rules for LINEAR filtering in the OpenGL Specification are applied to the base level of the texture image.

## Specs & Courses
- [GLSLangSpec.4.50 pdf](https://www.khronos.org/registry/OpenGL/specs/gl/GLSLangSpec.4.50.pdf)
- [glspec44.core pdf](https://www.khronos.org/registry/OpenGL/specs/gl/glspec44.core.pdf)
- [How to Use ComputeShader in OpenGL@OSU](https://www.khronos.org/assets/uploads/developers/library/2014-siggraph-bof/KITE-BOF_Aug14.pdf)