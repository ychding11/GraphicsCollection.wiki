Welcome to the GraphicsCollection wiki!
# Utah-teapot tessellation
[Utah-teapot](https://en.wikipedia.org/wiki/Utah_teapot) was created in 1975 by early computer graphics researcher Martin Newell, a member of the pioneering graphics program at the University of Utah. In this demo is composed of 32 Bezier Patch.
Each Bezier Patch was controlled by 16 control points. I used GPU tessellator hardware to evaluate on quad domain and generate triangle list.  

# Coding issue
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

# Tools
- [CubeMapGen](https://gpuopen.com/archive/gamescgi/cubemapgen/)
- [HDRShop](http://gl.ict.usc.edu/HDRShop/plugins.php)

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
