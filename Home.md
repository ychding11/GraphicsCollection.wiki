Welcome to the GraphicsCollection wiki!
# Utah-teapot tessellation
[Utah-teapot](https://en.wikipedia.org/wiki/Utah_teapot) was created in 1975 by early computer graphics researcher Martin Newell, a member of the pioneering graphics program at the University of Utah. In this demo is composed of 32 Bezier Patch.
Each Bezier Patch was controlled by 16 control points. I used GPU tessellator hardware to evaluate on quad domain and generate triangle list.  

## Tessellate Bezier Patch

![tessellate bezier patch](https://github.com/ychding11/GraphicsCollection/blob/master/demo/tesselate-bezeir-surface.png)

# DirectXMath 
## Data type
    HRESULT DirectX::CreateWICTextureFromFile( ID3D11Device* d3dDevice,
                                           ID3D11DeviceContext* d3dContext,
                                           const wchar_t* fileName,
                                           ID3D11Resource** texture,
                                           ID3D11ShaderResourceView** textureView,
                                           size_t maxsize )
This API does not support HDR format.
XMMATRIX definition    
>     union
>     {
>         XMVECTOR r[4];
>         struct
>         {
>             float _11, _12, _13, _14;
>             float _21, _22, _23, _24;
>             float _31, _32, _33, _34;
>             float _41, _42, _43, _44;
>         };
>         float m[4][4];
>     };

HLSL's keyword *row_major* and *column_major* dertermines how to intepret the fetched data in 
constant register. *column_major* is the default option for matrix in hlsl.

# Tools for environment map
- [CubeMapGen](https://gpuopen.com/archive/gamescgi/cubemapgen/)
- [HDRShop](http://gl.ict.usc.edu/HDRShop/plugins.php)

# Shading Model
## Phong Reflection Model
**phong reflection model formula:**     
![phong reflection model](https://github.com/ychding11/GraphicsCollection/blob/master/demo/phong-reflection-formula.svg)

**reflection vector calculation:**    
![reflection vector calculation](https://github.com/ychding11/GraphicsCollection/blob/master/demo/reflection-calculation.svg)

parameters for Phong Shading Model
> as1 -ka 0 0 0 -kd 0.55231 0.232 0.5612 -sp 30 -ks 0.262344 0.623421 0.1233 -dl -0.5 0.1234 -0.42 0.235 0.263 0.5 -pl 1.512 1.123 1.132 0.125 0.643 0.6423 -dl 0.125 0.125 0.125 0.125 0.125 0.125 -dl 0.6423 0.346 0.634 0.124 0.623 0.623 -dl 0.12312 0.512 0.1231 0.1231 0.123 0.5612 -dl 0.125 0.1245 0.321 1 1 1 -pl 1.512 1.3123 1.312 0.123 0.6236 0.623 -pl 1.1236 1.1236 1.6234 0.23460 0.3462 0.2346 -pl 1.2346 1.6342 1.423 0.123 0.632 0.6432 -pl 1.1236 1.6423 1.6423 0.123 0.632 0.6432
### Refrence
- [Phong Shading Demo](http://www.cs.princeton.edu/~andyz/basicshading)
- [Phong Reflection Model on wikipedia](https://en.wikipedia.org/wiki/Phong_reflection_model)

# Questions
1. discontinuities along the cube face edges in cubemap produces a hard seam artifact. So Why don't use spherical map?
2. What is the highest format of texture supported by latest GPU hardware, 16-bit/channel? 32-bit/channel?

# Refrence
- [ideas of environment mapping](http://web.cse.ohio-state.edu/~wang.3602/courses/cse5542-2013-spring/17-env.pdf)
- [environment map](http://www.cs.cmu.edu/~462/lectures/EnvMap.pdf)
- [physics and math of color and microfacet theory on siggraph 2015](http://blog.selfshadow.com/publications/s2015-shading-course/hoffman/s2015_pbs_physics_math_slides.pdf)
- [high resolution probes](http://gl.ict.usc.edu/Data/HighResProbes/)
- [paul debevec's page](http://www.pauldebevec.com/)
- [microsoft's sample about HDR](https://msdn.microsoft.com/en-us/library/windows/desktop/bb153294(v=vs.85).aspx)
- [arcball](https://braintrekking.wordpress.com/2012/08/21/tutorial-of-arcball-without-quaternions/)
- [GPU Programming Course](http://cis565-fall-2014.github.io/studentwork.html)
- [Phong Shading](http://www.cs.princeton.edu/~andyz/basicshading)
- [Phong Model wiki](https://en.wikipedia.org/wiki/Phong_reflection_model)
- [How to generate torus mesh](http://paulbourke.net/geometry/torus/)
- [Microfacet Models for Refraction through Rough Surfaces](https://www.cs.cornell.edu/~srm/publications/EGSR07-btdf.pdf)
- [sampling-microfacet-brdf](https://agraphicsguy.wordpress.com/2015/11/01/sampling-microfacet-brdf/)
- [WebGL Debugging wiki](https://www.khronos.org/webgl/wiki/Debugging)
- [How WebGL Works](https://webglfundamentals.org/webgl/lessons/webgl-how-it-works.html)
- [Stackoverflow disscussion about how webgl works](https://stackoverflow.com/questions/7328472/how-webgl-works)
- [WebGL Water Shader](https://github.com/heguanyu/WebGLWaterShader)

