## Deferred rendering
### Problems of Lighting
- fragments getting ran through fragment shader might not actually be seen on screen, **wasting time**.
- objects without reach of the light may still end up with running fragments shader, **wasting time**. 
- Ideally, lighting calculations would be performed in **image space** 
  - Only ran on those fragments that have ended up as pixels in the final back buffer.
  - It is a way to make real-time lighting a form of post-processing effect.

### Concepts in Deferred rendering
- **deferred rendering** is a multipass rendering algorithm
  - one to draw the world, one to light it, and one to present the results on screen
- What is **G-Buffer** ?
  - **Deferred rendering** works by splitting up data needed to perform lighting calculations into a number of **screen sized buffers**, which together are known as the **G-Buffer**.
  - a frame buffer object with multiple attachments

### Frame Buffer Objet in OpenGL
- OpenGL FBOs support multiple rendering targets
  - that is, a **single fragment shader** can write to **multiple colour attachments**. 
  - The number of colour attachments supported is **dependent on your graphics hardware**, but may be as many as 8 separate
attachments.
- Example of rendering to multiple target 
  - you might want to store the displayed scene’s normals on a per pixel basis in order to do some extra processing on them later.
  - you might want to write fragments above a certain luminance to a separate render target in order to blur them later. 
- The beauty of multiple render targets 
  - whatever rendering information you think you might need, you can get on a per pixel basis, and store into a texture.


## Reference
- [Deferred Rendering](https://research.ncl.ac.uk/game/mastersdegree/graphicsforgames/deferredrendering/Tutorial%2015%20-%20Deferred%20Rendering.pdf)