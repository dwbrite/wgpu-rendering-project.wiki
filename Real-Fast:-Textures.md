## Putting the texture on the GPU

[Create a `Texture`](https://docs.rs/wgpu/0.5.2/wgpu/struct.Device.html#method.create_texture) using a new [`TextureDescriptor`](https://docs.rs/wgpu/0.5.2/wgpu/struct.TextureDescriptor.html).

Load your image bytes into your program however you wish (gltf-rs does this for you - Learn Wgpu uses the `image` crate to do this).

[Create a `Buffer` with said byte data](https://docs.rs/wgpu/0.5.2/wgpu/struct.Device.html#method.create_buffer_with_data). Then [copy that `Buffer` to the `Texture`](https://docs.rs/wgpu/0.5.2/wgpu/struct.CommandEncoder.html#method.copy_buffer_to_texture) you just made. (And don't forget to finish+submit your command).

Using the `Texture` you just created, [create a default `TextureView`](https://docs.rs/wgpu/0.5.2/wgpu/struct.Texture.html#method.create_default_view).

[Create a `Sampler`](https://docs.rs/wgpu/0.5.2/wgpu/struct.Device.html#method.create_sampler) using a new `SamplerDescriptor`.

## Create a bind group

It's time to [create a `BindGroupLayout`](https://docs.rs/wgpu/0.5.2/wgpu/struct.Device.html#method.create_bind_group_layout). This is done with a new [`BindGroupLayoutDescriptor`](https://docs.rs/wgpu/0.5.2/wgpu/struct.BindGroupLayoutDescriptor.html) which defines two bindings to be used in the fragment shader:
1. a [`BindingType`](https://docs.rs/wgpu/0.5.2/wgpu/enum.BindingType.html)`::SampledTexture` and
2. a `BindingType::Sampler`.

Next [create a `BindGroup`](https://docs.rs/wgpu/0.5.2/wgpu/struct.Device.html#method.create_bind_group) using the previously created `TextureView` and `Sampler` in the bindings, and the `BindGroupLayout`.

Put the `BindGroupLayout` and `BindGroup` into a struct we'll call a `WgpuTexture`.

## Rendering with your texture

### Rust

When creating the `PipelineLayout`, include the `WgpuTexture`'s `BindGroupLayout` in the bind_group_layouts.

Finally, before you draw your RenderPass, just [add the `WgpuTexture`'s `BindGroup`](https://docs.rs/wgpu/0.5.2/wgpu/struct.RenderPass.html#method.set_bind_group)

### GLSL

Declare the new TextureView and Sampler uniforms.
`N` represents which BindGroup this is. In this example + the gltf loading example, `N` would be 0.

```glsl
layout(set = N, binding = 0) uniform texture2D t_diffuse;
layout(set = N, binding = 1) uniform sampler s_diffuse;
```

You can access the color at a coordinate like:

```glsl
vec4 tex_color = texture(sampler2D(t_diffuse, s_diffuse), v_tex_coords);
```
