### How to feed 3D Model data into Render
- How does render hold 3D Model data with different formats ?
  - (wavefront object), parametric surface(utah teapot), simple mesh(cube, quad, sphere).
### How does Render response to user input 
- **Back Buffer change** , move Camera
  - This change always cause resource reclaim, Camera projection update.
- Parameter Change
### How does Render handle different views and view port mapping flexibly?
- It is a common requirement 
### How to update Shader Parameters
- Category of Shader Parameters
  - Camera parameters Light parameters
  - Shader specific parameters 
- Use a big Constant Buffer
- How should Camera and Light interact with Shader Parameter, so that the update process is easy ?
- How to handle user input and global render option ?
### How to control render process
- How to control render pass which maybe determined by different render algorithms ?
  - render state switch frequently
  - apply different shader program in different pass

## Case Study
There is a small framework for D3D12 in [DeferredTexturing](https://github.com/TheRealMJP/DeferredTexturing) in github.
I would give a review and hope to learn something.

<!--
/// Create Device & Check Feature Requirements
/// Create "Command Allocator" and "Main Command List" and "Main Command Queue"
/// Initialize "Fence"
/// Other Resources Init:
///   All kinds of Descriptor table, 
///   All Possible descriptor of Sampler, RasterizerState, BlendState, DepthStencilState.
///   Shader Resource View.
/// Create "Compute & Copy" related Command List and Command Queue
/// Create Root Signature
/// Create Compute PSO
void Initialize(D3D_FEATURE_LEVEL minFeatureLevel, uint32 adapterIdx)
-->
