# Notes about Texture in GLSL
- Texture lookup functions are available in all shading stages.
  > - Texture data can be stored by the GL as single-precision floating point, unsigned normalized integer, unsigned integer or signed integer data.
  > - If an integer sampler type is used, the result of a texture lookup is an ivec4. If an unsigned integer sampler type is used, the result of a texture lookup is a uvec4. If a floating-point sampler type is used, the result of a texture lookup is a vec4.
- **automatic level of detail** is computed only for fragment shaders.
