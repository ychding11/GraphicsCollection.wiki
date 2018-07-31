## How to transfer Model data into Render?
  - How does render hold the Model data which always have different format?
    - wavefront object
    - utah teapot parametric surface
    - cube, quad, sphere
## How to update shader parameters?
- Category of Shader Parameters
  - Camera parameters
  - Light parameters
  - shader specific parameters 
- How should Camera and Light interact with Shader Parameter, so that the update process is easy ?
- How to handle user input and global render option ?
- How to control render pass which maybe determined by different render algorithms ?
  - render state switch frequently
  - apply different shader program in different pass