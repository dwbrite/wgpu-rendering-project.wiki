_Woah_

_Wait_

_What?!_

Yeah buddy, you drew a triangle, now you're ready to draw a suzanne. :sunglasses:

Here's the plan, big man:

Hop off the can, drop into Blender-san, create a Suzanne, and add a material with a texture - bam - save the texture as a png, paint some vertices, and export as gltf.

Now, how does a gltf file work? Truthfully I have no idea, but you don't really need to know everything yet.

I think you can have scenes, and multiple objects, and you can even handle animation in there - but that's not the point of today.

Rtfm of gltf-rs to import everything you need to get started. It's really only like 5 lines.

TL;DR: A "mesh" is made of zero or more "submeshes" (in this case one). A submesh is made of "primitives", which are simply a set of vertices, a material, and a set of indices. For our purposes, a material is just a diffuse texture. We can get into roughness, metalness, et al later.

To abstract this a bit, let's create a "PrimitiveIntermediate" struct which contains a set of vertices, the diffuse texture (+/info), and a set of indices.

We'll need to add another field to our `Vertex` struct to support the diffuse texture we need: `tex_coords`, an [f32;2] for UV maps.

Don't forget to update the `VertexBufferDescription`!

Now we need to turn the Suzanne.gltf into something useful. Ideally you would iterate through each mesh, submesh, and primitive, but we're lazy, so let's just grab the first of each and call it a day. Create your vertices the available data, and then create your PrimitiveIntermediate. Make sure to grab the texture info!

Next, let's create some `Buffer`s:

Turn the Vertices into a Buffer (ezpz)

Turn the Indices into a Buffer, but you don't even need a special descriptor! Isn't that neat.

Create [everything you need for a texture](http://example.com) (which I'll just call a `WgpuTexture`)

Add the texture's bind_group_layout to the `RenderPipeline`'s `PipelineLayout`.

shader modules? Same thing as last time, just update your shaders.

The [vertex shader](https://github.com/dwbrite/wgpu-rendering-project/blob/ee014e6c5257018034f56901ba8de0b96ff0b004/src/gltf.vert) now receives tex_coords and spits them out to the fragment shader.

The [fragment shader](https://github.com/dwbrite/wgpu-rendering-project/blob/ee014e6c5257018034f56901ba8de0b96ff0b004/src/gltf.frag) now samples from the texture buffer.

Once that's done we can create a RenderPipeline using the shader modules and VertexBufferDescriptor from earlier. (deja vu)

## render()

Grab the next swapchain image

Create a `CommandEncoder`

Begin a `RenderPass` using the command encoder

Set the `RenderPass`'s pipeline 

Set one of `RenderPass`'s bind_group to the diffuse_texture's BindGroup 

Set the `RenderPass`'s vertex buffer 

Set the `RenderPass`'s index buffer

Draw the `RenderPass` _indexed_ (0..num_indices)

Finish the CommandEncoder and send the resulting CommandBuffer to the command Queue

## holy shit

you drawed a suzanne

you're literally amazing

"but wait", you might shout

"suzanne is all flat! her ears are missing!"

yes my child, I know. But that's okay. It seems Vulkan doesn't like rendering things outside of some z range. I actually hard-coded the z as 0.0 in my vertex shader so that it renders properly. You may want to do the same, but it doesn't matter much.

You may also experience some issues where some things are drawn in front of where they should be. That's because we don't have a depth buffer yet. And z is always 0.0, basically nothing on the GPU knows what to draw first, it's all insanity. As long as your texture shows up well and good, then we're on the right path.

you're such a pro now that I bet you could almost rewrite blender with wgpu. almost.