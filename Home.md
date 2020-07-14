Welcome to the `wgpu-rendering-project` wiki!

Here I'll be taking notes on the usage of wgpu.
It will probably be pretty scattered, but maybe I'll format it into something useful one day.

The `wgpu` workflow is very similar to vulkan 

Vulkan | Wgpu
--- | ---
Create Instance | --
Create Surface | Create Surface
Select physical device | Request physical device "adapter"
Create logical device & get queues | Request logical device & get queues
Create pools* | Create pools*
Create render pass(es) | Create render pass(es)
Create swapchain and get images | Create swapchain and get images

To get started with wgpu, [Learn Wgpu](https://sotrh.github.io/learn-wgpu/) is probably the best resource. But I got a little lost with all the code. I'm much better with reading an docs and an overview of systems, then putting everything together myself. That's why I'm writing this wiki! My goal is to describe how to use wgpu in as few words as possible, and with near-zero code.

In the wise words of Ernest Hemingway: "_Why waste time say lot word when few word do trick_"?

Once you have a window and swapchain, it's time to [Draw You a Triangle for Great Good!](https://github.com/dwbrite/wgpu-rendering-project/wiki/Draw-You-a-Triangle-for-Great-Good)


***
\* _I have no idea how similar creating resource pools is, but uh... let's just call it close enough._ 

***

## TODO 

- Projection matrices +/ uniforms
- Instancing