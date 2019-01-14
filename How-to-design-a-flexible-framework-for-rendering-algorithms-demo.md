<!--
### How to feed 3D Model data into Render
- How does render hold 3D Model data with different formats ?
  - (wavefront object), parametric surface(utah teapot), simple mesh(cube, quad, sphere).
### How does Render response to user input 
- **Back Buffer Update** , Camera Updates
  - It always causes resource reclaim, Camera projection update.
- Render Parameter Updates
- UI Update
- A global render option to record all such update ?
### How does Render handle different views
- It is a common requirement, for example, debug view
### How to update Shader Parameters
- Category of Shader Parameters
  - Camera parameters Light parameters
  - Shader specific parameters 
- Use a big Constant Buffer
- How should Camera and Light interact with Shader Parameter, so that the update process is easy ?
### How to control render process
- How to control render pass which maybe determined by different render algorithms ?
  - render state switch frequently
  - apply different shader program in different pass
-->

### practical for GlobalIllumination code
- A self-contained **assert system** to check parameter and conditions. It would give a unified feeling.
  - It requires a detailed plan about **return value** of function call.
- Different Camera, Camera Parameter leads to Uniform Buffer Update.
  - Camera holds a device resource to update by itself ?
  - Camera notify 3rd module to do that ? 
- Different Render Target: Final Scene, Scene Depth, Shadow Map, G-Buffer
- Mesh Data & Device Buffer
- Different Render Pass & Different Render Target & Different Vertex Layout
- UI system and Font Rendering
- Separate Init Stage to make it more flexible 

## Case Study
There is a small framework for D3D12 in [DeferredTexturing](https://github.com/TheRealMJP/DeferredTexturing) in github.
I would give a review and hope to learn something.
### Window and swap chain update
- a class Window to handle stuff involving with windows system.
- a class App register a call back function to handle swap chain rebuild.
### User options
- It is a little complicated design. 
  - [class Setting](https://github.com/TheRealMJP/DeferredTexturing/blob/master/SampleFramework12/v1.01/Settings.h#L68)
  - [class SettingsContainer](https://github.com/TheRealMJP/DeferredTexturing/blob/master/SampleFramework12/v1.01/Settings.h#L447)
  - [struct ConstantBuffer](https://github.com/TheRealMJP/DeferredTexturing/blob/master/SampleFramework12/v1.01/Graphics/GraphicsTypes.h#L141)
    - A wrap to Raw D3D12 Buffer to make it easy to use in Framework.
- It Put it in framework to make it deeply involved with application. It should give a way and let app to do it.
  - Perhaps by pure virtual function to enforce app to implement its own way. 
### It takes a long time to startup
- After profiling, [LoadMaterialResources(meshMaterials, fileDirectory, settings.ForceSRGB, materialTextures)](https://github.com/TheRealMJP/DeferredTexturing/blob/master/SampleFramework12/v1.01/Graphics/Model.cpp#L539)
- Is is possible to apply multi-threading ?
### Shader Management
- The exposed interface is quit simple.
  - The main interface is [CompileFromFile()](https://github.com/TheRealMJP/DeferredTexturing/blob/master/SampleFramework12/v1.01/Graphics/ShaderCompilation.cpp#L529)
  - The main data type is [CompiledShaderPtr](https://github.com/TheRealMJP/DeferredTexturing/blob/master/SampleFramework12/v1.01/Graphics/ShaderCompilation.h#L89)

<!--
- Module Init Stage: Shader Permutation, Resource Initialize, Resource bindings by Root Signature.
- PSO Creation: create all needed PSO, it based on init stage(shader object and resource bindings).

- Other Utilities between them.

- PSO Destruction: It is the oppose side to PSO Creation. Deferred way is preferred.
- Module Shutdown: It is to destroy Root Signature Object.

- Sky Rendering
- Post Process: Temp Render Targets maintain

-->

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

[Compare Visual Studio 2017 IDEs](https://visualstudio.microsoft.com/vs/compare/)
https://www.reddit.com/r/pcmasterrace/comments/433c5x/can_someone_explain_lod_bias_texture_filtering/
-->

- [mitsuba](https://mynameismjp.wordpress.com/2015/04/04/mitsuba-quick-start-guide/)