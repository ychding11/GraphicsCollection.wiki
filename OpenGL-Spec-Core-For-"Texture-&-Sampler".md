## Texture Notes
- Texture Category
  > - Cube maps are special two-dimensional array textures with six layers that represent the faces of a cube.
- OpenGL Commands <sup>160, 182/784, glspec44.core.pdf</sup>
  > - `void ActiveTexture( enum texture )` specifies the **active texture unit** selector.
  >    - The active texture unit selector selects the texture image unit accessed by commands involving texture image processing. Such commands include `TexParameter, TexImage, BindTexture,` and queries of all such state.
  > - `void GenTextures( sizei n, uint *textures );`
  > - `void BindTexture( enum target, uint texture );`
  >   - The new texture object bound to target is, and remains a texture of the dimensionality and type specified by **target** until it is deleted.
  >   - TEXTURE_1D, TEXTURE_2D, TEXTURE_3D, TEXTURE_1D_ARRAY, TEXTURE_2D_ARRAY, TEXTURE_RECTANGLE, TEXTURE_BUFFER, TEXTURE_CUBE_MAP,TEXTURE_CUBE_MAP_ARRAY, TEXTURE_2D_MULTISAMPLE, and TEXTURE_2D_MULTISAMPLE_ARRAY
  >   - BindTexture may also be used to bind an existing texture object to any of these targets. If the bind is successful no change is made to the state of the bound texture object, and any previous binding to target is broken.

- The name space for texture objects is the unsigned integers, with zero reserved by the GL to represent the default texture object.
- A texture object may be bound to more than one texture unit simultaneously. After a texture object is bound, any GL operations on that target object affect any other texture units to which the same texture object is bound.

## Sampler Notes
- The state necessary for texturing can be divided into two categories
  > - The first category represents dimensionality and other image parameters.
  > - The second category represents sampling state.
  > - A sampler object may be created to encapsulate only the second category of a texture object.

- Texture Image Loads and Stores
  > - The **GL implementation** provides an array of image units numbered beginning with zero, with the total number of image units provided given by the implementation-dependent value.
  > - The contents of a texture may be made available for shaders to **read and write** by binding the texture to one of a collection of **image units**.
    - How to understand **image units** in SPEC ?
  > - API <sup>257, 279/784, glspec44.core.pdf</sup>
  > - `void BindImageTexture( uint unit, uint texture, int level, boolean layered, int layer, enum access, enum format );`
  