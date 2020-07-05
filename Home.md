Welcome to the wgpu-rendering-project wiki!

Here I'll be taking notes on the usage of wgpu.
It will probably be pretty scattered, but maybe I'll format it into something useful one day.

With that said, let's begin!

The `wgpu` workflow is very similar to vulkan 

<insert "vulkan's first 1000 loc" image>.

Vulkan | Wgpu
--- | ---
Create Instance | --
Create Surface | Create Surface
Select physical device | Request physical device "adapter"
Create logical device & get queues | Request logical device & get queues
Create pools | Create pools
Create render pass(es) | Create render pass(es)
Create swapchain and get images | Create swapchain and get images

Really quite similar, eh?
(Creating pools might a little bit of a different process, but I'm not quite familiar enough with both to say yet.)

Onto some fun stuff!

