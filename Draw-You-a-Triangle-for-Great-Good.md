## Foreword

Make sure you've read the first few chapters of [Learn Wgpu](https://sotrh.github.io/learn-wgpu/), `Introduction` through `The Swapchain`, so that you have the tools you need to get started.

#### Prerequisites

* `Surface`
* `Adapter`
* `Device`
* `Queue`
* `SwapChain`

## Vertices & Shaders

First, [create some vertices](https://github.com/dwbrite/wgpu-rendering-project/wiki/Real-Fast:-Vertices) and [get them ready for use](https://github.com/dwbrite/wgpu-rendering-project/wiki/Real-Fast:-Vertices#using-vertexdata).

Now you should have `Buffer` of vertices and an easy way to get the `VertexBufferDescriptor` of said vertices.

At some point you'll need to write shaders. The vertex shader for this example looks like:

```glsl
#version 450

layout(location=0) in vec3 a_position;
layout(location=1) in vec3 a_color;

layout(location=0) out vec3 v_color;

void main() {
    v_color = a_color;
    gl_Position = vec4(a_position, 1.0);
}
```

```glsl
// shader.frag
#version 450

layout(location=0) out vec4 f_color;

void main() {
    f_color = vec4(0.3, 0.2, 0.1, 1.0);
}
```

You'll need to [compile to spirv](https://docs.rs/shaderc/0.6.2/shaderc/struct.Compiler.html#method.compile_into_spirv) with [`shaderc`](https://crates.io/crates/shaderc), then [read the spirv into bytes](https://docs.rs/wgpu/0.5.2/wgpu/fn.read_spirv.html), and [create your `ShaderModule`s](https://docs.rs/wgpu/0.5.2/wgpu/struct.Device.html#method.create_shader_module).

Once that's done we can [create a `RenderPipeline`](https://docs.rs/wgpu/0.5.2/wgpu/struct.Device.html#method.create_render_pipeline) using the shader modules and `VertexBufferDescriptor` from earlier.

We'll talk about indices later, but for now use `index_format: IndexFormat::Uint32`.

## render() -- the function we call every "frame"

Grab the [next swapchain image](https://docs.rs/wgpu/0.5.2/wgpu/struct.SwapChain.html#method.get_next_texture)

[Create a `CommandEncoder`](https://docs.rs/wgpu/0.5.2/wgpu/struct.Device.html#method.create_command_encoder)

[Begin a `RenderPass`](https://docs.rs/wgpu/0.5.2/wgpu/struct.CommandEncoder.html#method.begin_render_pass) using the command encoder

[Set the RenderPass's pipeline](https://docs.rs/wgpu/0.5.2/wgpu/struct.RenderPass.html#method.set_pipeline)

[Set the RenderPass's vertex buffer](https://docs.rs/wgpu/0.5.2/wgpu/struct.RenderPass.html#method.set_vertex_buffer)

[Draw the RenderPass](https://docs.rs/wgpu/0.5.2/wgpu/struct.RenderPass.html#method.draw_indexed) (use indices `0..3`)

[Finish the CommandEncoder](https://docs.rs/wgpu/0.5.2/wgpu/struct.CommandEncoder.html#method.finish) and [submit the resulting CommandBuffer to the command Queue](https://docs.rs/wgpu/0.5.2/wgpu/struct.Queue.html#method.submit)

## Done!

you've drawn a hello triangle!

good job, you :)