## Foreword

In order to send information to the GPU, we need to be able to turn structs into bytes.
To do this, we'll be using the `bytemuck` crate. Specifically, we'll be using [`bytemuck::Pod`](https://docs.rs/bytemuck/1.2.0/bytemuck/trait.Pod.html). 

`Pod` means "plain old data". There are some restrictions with `Pod`, such as `bool` and `char` being illegal, and (I think?) the data must 16 byte aligned without padding - which means, for example, that `u8` must come in pairs. _Plain old data must also be [Zeroable](https://docs.rs/bytemuck/1.2.0/bytemuck/trait.Zeroable.html) and `Copy`able._

Now that we have that out of the way, how do we use `Pod`? Say we have a struct `Vertex` which follows the above rules. Simply add the `#[repr(C)]` and `#[derive(Copy)]` attributes to `Vertex`. Then impl the `Zeroable` and `Pod` traits for `Vertex`. Easy! You'll probably want to derive `Clone` and `Debug` for ease of use later :wink:

```rust
#[repr(C)]
#[derive(Copy, Clone, Debug)]
struct GltfVertex { ... }

unsafe impl bytemuck::Zeroable for GltfVertex {}
unsafe impl bytemuck::Pod for GltfVertex {}
```


## Position and Color

The first vertices you'll create will probably have a `position: [f32;3],` and a `color: [f32;3]`

With those fields, here's how you'd manually create the "hello triangle". very cool. :sunglasses:
```rust
let triangle_verts = vec![
    Vertex { position: [0.0, 0.5, 0.0], color: [1.0, 0.0, 0.0] },
    Vertex { position: [-0.5, -0.5, 0.0], color: [0.0, 1.0, 0.0] },
    Vertex { position: [0.5, -0.5, 0.0], color: [0.0, 0.0, 1.0] },
];
```