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

To get started with wgpu, [Learn Wgpu](https://sotrh.github.io/learn-wgpu/) is probably the best resource. But I got a little lost with everything going on (in my code and in the tutorials).

I recommend following the first two beginner chapters and coming back here because (lean in close, this is a big secret) what I write is betterer for you. Trust :wink:.

The idea is, I tell you how things work at a high level, you take my words and read the wgpu docs, turn that into code, and you come out with a better understanding than if you had tried to copy code from Learn Wgpu.

(I'm not saying Learn Wgpu is bad, it's just quite verbose and tends to dump code on you. It can be difficult to determine where those code dumps should go, which means you have to go into the code on github and read it to figure out where changes are. This is especially a problem in the "Textures and bind groups" section.) 

In the wise words of Ernest Hemingway: "_Why waste time say lot word when few word do trick_"?

Once you have a window and swapchain, it's time for fun stuff!

[Draw you a triangle for great good](https://github.com/dwbrite/wgpu-rendering-project/wiki/How-to-Hello-Triangle-(without-code))
