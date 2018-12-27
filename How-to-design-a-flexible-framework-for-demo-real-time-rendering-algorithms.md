## How to transfer Model data into Render?
  - How does render hold the Model data which always have different format?
    - wavefront object
    - utah teapot parametric surface
    - cube, quad, sphere
## How is Render notified by **Back Buffer change** ?
- This change always cause resource reclaim, Camera projection update.
## How does Render handle different view and viewport mapping flexibly?
- It is a common requirement 
## How to update shader parameters?
- Category of Shader Parameters
  - Camera parameters
  - Light parameters
  - shader specific parameters 
- How should Camera and Light interact with Shader Parameter, so that the update process is easy ?
  - When chages occur, how to trigger parameter update?
- How to handle user input and global render option ?
## How to control render process
- How to control render pass which maybe determined by different render algorithms ?
  - render state switch frequently
  - apply different shader program in different pass