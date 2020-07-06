What does it take to get "Hello Triangle"?

This is a high level overview intended to get you familiar with the API.

I very much recommend reading this and writing code on your own using the docs from docs.rs! 


## prerequisites
Before you start reading this, make sure you have a surface, adapter, device, queue, and swapchain.

## getting stuff ready

First, make some vertices - screen space is (-1.0, -1.0) to (1.0, 1.0) :^)

Include some colors, too!

That might look like:

    Vertex { position: [0.0, 0.5, 0.0], color: [1.0, 0.0, 0.0] },
    Vertex { position: [-0.5, -0.5, 0.0], color: [0.0, 1.0, 0.0] },
    Vertex { position: [0.5, -0.5, 0.0], color: [0.0, 0.0, 1.0] },

Now create a `Buffer` with that data! (dep: `bytemuck`)

Next, create a `VertexBufferDescriptor` so that the vertex shader knows how a "Vertex" is defined.

At some point you'll need to write your shaders. The vertex shader for this example looks like:

```
#version 450

layout(location=0) in vec3 a_position;
layout(location=1) in vec3 a_color;

layout(location=0) out vec3 v_color;

void main() {
    v_color = a_color;
    gl_Position = vec4(a_position, 1.0);
}
```

Note how the data flows from the VertexBufferDescriptor to the vertex shader. Data going `out` of the vertex shader goes `in` to the fragment shader. very cool.

```
// shader.frag
#version 450

layout(location=0) out vec4 f_color;

void main() {
    f_color = vec4(0.3, 0.2, 0.1, 1.0);
}
```

You'll need to compile and create `ShaderModule`s out of this GLSL. (dep: `shaderc`)

Once that's done we can create a `RenderPipeline` using the shader modules and VertexBufferDescriptor from earlier.
We'll talk about indices later, but for now use `index_format: IndexFormat::Uint32`.

## render() -- the function we call every "frame"

Grab the next swapchain image

Create a `CommandEncoder`

Begin a `RenderPass` using the command encoder

Set the RenderPass's pipeline
Set the RenderPass's vertex buffer
Draw the RenderPass (use indices `0..3`)

Finish the CommandEncoder and send the resulting CommandBuffer to the command Queue


## you did it

you drew a hello triangle

good job, you