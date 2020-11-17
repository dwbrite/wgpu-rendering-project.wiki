## Foreword

In order to send information to the GPU, we need to be able to turn structs into bytes.
To do this, we'll be using the `bytemuck` crate. Specifically, we'll be using [`bytemuck::Pod`](https://docs.rs/bytemuck/1.2.0/bytemuck/trait.Pod.html). 

`Pod` means "plain old data". There are some restrictions with `Pod`, such as `bool` and `char` being illegal, and (I think?) the data must 16 byte aligned without padding - which means, for example, that `u8` must come in pairs. _Plain old data must also be [Zeroable](https://docs.rs/bytemuck/1.2.0/bytemuck/trait.Zeroable.html) and `Copy`able._

Now that we have that out of the way, how do we use `Pod`? Say we have a struct `VertexData` which follows the above rules. Simply add the `#[repr(C)]` and `#[derive(Copy)]` attributes to `VertexData`. Then impl the `Zeroable` and `Pod` traits for `VertexData`. Easy! You'll probably want to derive `Clone` and `Debug` for ease of use later :wink:

```rust
#[repr(C)]
#[derive(Copy, Clone, Debug)]
struct VertexData { ... }

unsafe impl bytemuck::Zeroable for VertexData {}
unsafe impl bytemuck::Pod for VertexData {}
```


## Position and Color (`VertexData` v1)

The first vertices you'll create will probably have a `position: [f32;3],` and a `color: [f32;3]`

Remember, 2D screen space is `(-1.0, -1.0)` to `(1.0, 1.0)`.

With those fields, here's how you'd manually create the "hello triangle". very cool. :sunglasses:
```rust
let triangle_verts = vec![
    VertexData { position: [0.0, 0.5, 0.0], color: [1.0, 0.0, 0.0] },
    VertexData { position: [-0.5, -0.5, 0.0], color: [0.0, 1.0, 0.0] },
    VertexData { position: [0.5, -0.5, 0.0], color: [0.0, 0.0, 1.0] },
];
```

## Using `VertexData`

[Create a `Buffer` with some byte data](https://docs.rs/wgpu/0.5.2/wgpu/struct.Device.html#method.create_buffer_with_data)! (You may need to [cast into a byte slice ](https://docs.rs/bytemuck/1.2.0/bytemuck/fn.cast_slice.html) with bytemuck.)

Create a [`VertexBufferDescriptor`](#the-vertexbufferdescriptor) so that the vertex shader knows how your data is organized.

#### GLSL

TODO?

### The VertexBufferDescriptor

Renderers can have many different types of vertices, so a [`VBDesc`](#the-vbdesc-trait) trait is typically created. This trait defines a common `VertexBufferDescriptor`!

Now, [`VertexBufferDescriptor`](https://docs.rs/wgpu/0.5.2/wgpu/struct.VertexBufferDescriptor.html)s are a pretty gnarly at first glance, but most of the meat is in the `attributes`.

`attributes` is just a slice of [`VertexAttributeDescriptor`](https://docs.rs/wgpu/0.5.2/wgpu/struct.VertexAttributeDescriptor.html)s. An attribute essentially represents a field in the `VertexData` struct or, rather, any struct which impl's `VBDesc`! 

Each attribute's `offset` is the size of all previous attributes' format size, in bytes. For example, if the first attribute is a `Float3` (aka `[f32;3]`), its size is `(32*3)/8`, or `12` bytes. That means the second element's offset is `12`! The first element's offset is always `0`.

#### The `VBDesc` Trait
Simple!
```rust
trait VBDesc {
    fn desc<'a>() -> wgpu::VertexBufferDescriptor<'a>;
}
```