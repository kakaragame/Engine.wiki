The chunk shader format is used by the chunk pipeline by default. The Chunk Pipeline is used by the [ChunkHandler](https://ci.kingtux.dev/job/Kakara%20Engine/javadoc/org/kakara/engine/renderobjects/ChunkHandler.html).
# Vertex
## Layouts
```glsl
layout (location=0) in vec3 position;
layout (location=1) in vec2 texCoord;
layout (location=2) in vec3 vertexNormal;
layout (location=3) in vec2 overlayCoord;
layout (location=4) in float[1] hasTexture;
```
## Uniforms
```glsl
uniform mat4 modelViewMatrix;
uniform mat4 projectionMatrix;
uniform mat4 modelLightViewMatrix;
uniform mat4 orthoProjectionMatrix;
```
# Fragment
```glsl
uniform sampler2D textureAtlas;
uniform Material material;
```
Plus the [Lighting Format](lighting-format)