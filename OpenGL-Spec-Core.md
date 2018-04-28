## Notes
- Texture Image Loads and Stores
  > - The **GL implementation** provides an array of image units numbered beginning with zero, with the total number of image units provided given by the implementation-dependent value.
  > - The contents of a texture may be made available for shaders to **read and write** by binding the texture to one of a collection of **image units**.
    - How to understand **image units** in SPEC ?
  > - API 
  > -  `void BindImageTexture( uint unit, uint texture, int level, boolean layered, int layer, enum access, enum format );`
  