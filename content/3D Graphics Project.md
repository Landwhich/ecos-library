---
tags:
cssclasses:
---
# Intro
After creating a barebones 3D cube spinner in C, I've been wanting to explore graphics programming using a proper API, and have landed on Vulkan. I'm not sure as of yet how far the project will grow, but the project has potential for learning in a wide area and large depth of individual fields.

I'll keep a tally going of progress made and avenues to explore in the goals section

# Goals
Obviously, improvement in graphics processing and understanding of GPUs is a given. I'd like to and will gain this experience simply by way of working on the fundamental aspects of the renderer itself. The additional learning will come from the direction I intend to take the project. 

I'd like to create a physics visualization sim but also a game engine. Something like a game engine will create the opportunity to dive deep in memory management and more architecture decisions, but a sim will allow for easier immediate directive to optimizations and time to better understand some cool physics concepts. It's entirely possible I'll fork it and implement both, but my decision will come down to which specific learning goals I'll be fulfilling.
## Progress
- [x] ***Hello World*** - Basic renderer architecture with fundamental rendering capabilities (UBOs, SSBOs, etc... ) <a href="#progress.helloworld">Done!</a>
	- [x] Triangle App 
	- [x] VBOs and IBOs [PR](https://github.com/Landwhich/gvis/commit/8bdc7101b83289807943bcef7fbcf7a0c9040f41)
	- [x] UBOs
	- [x] Textures
	- [x] Depth Testing [PR](https://github.com/Landwhich/gvis/commit/fa93c40fe92ec478579840a6928be03bd8d09ef5)
- [ ] ***Resources*** - Land on some architecture to abstract model and resource loading <a href="#progress.resources">Under construction...</a>
	- [x] Simple Model Loads
	- [x] Set up CMake [PR](https://github.com/Landwhich/gvis/pull/3)
	- [x] Resource and Shader Segmentation in Render Construction [PR](https://github.com/Landwhich/gvis/commit/1df1bdb749f639ddd9aea870ef2342ddd1ab54c6)
		- [x] Segmented Device
		- [x] Context Classing
		- [x] Swapchain Classing
		- [x] Descriptor Classing
		- [x] Pipelines
			- [x] Shader Modules [PR](https://github.com/Landwhich/gvis/pull/10)
			- [x] Basic Pipeline Types
			- [x] Decouple Matrices using Push and Descriptors [PR](https://github.com/Landwhich/gvis/commit/1df1bdb749f639ddd9aea870ef2342ddd1ab54c6)
		- [x] Smart Resource Generics and Layout
			- [x] Resource Generics and Management
			- [x] Textures
			- [x] Mesh Objects 
	- [x] Simple ECS [PR](https://github.com/Landwhich/gvis/commit/1df1bdb749f639ddd9aea870ef2342ddd1ab54c6)
		- [x] Simple Entity Registry and Component System
		- [x] transform and mesh components
	- [ ] Public Model Loader API
		- [ ] Decoupled Mesh, Mesh Component, and Model Construction Types
		- [ ] Smart Model and Vertex Loading
			- [ ] Smart Filetype Deduction
- [ ] ***Eyeballs*** - Camera system using extended UBOs <a href="#progress.eyeballs">Under construction...</a>
	- [x] Camera controls via platform input [PR](https://github.com/Landwhich/gvis/pull/12)
	- [x] Separation of camera transforms from models in Pipeline
	- [ ] Smooth Movement Control, Ergonomics, and LERP
		- [ ] LERP Math
		- [ ] Better Time Resource
		- [ ] Simple Hotkeys
- [ ] ***Polishing the Basics*** - Additional much needed features (MSAA, Mipmaps, and more to add) <a href="#progress.polishingthebasics">Under construction...</a>
	- [ ] Mipmaps
	- [ ] MSAA
	- [ ] Additional Shaders and Effects
	- [ ] Text
		- [ ] Seperate Text Pipeline
		- [ ] Text Rendering algo
		- [ ] 
- [ ] ***Hello World II***  - Improvements on fundamental architecture, like dynamic pipeline for compute shaders)
	- [ ] Separate Compute Shader Pipeline 
	- [ ] Improved Pipelining "Hot swap"
		- [ ] Lazy Construction for Different Shaders and Layouts
		- [ ] Extend Dynamic Rendering Customization
- [ ] ***Resources II*** - More resources and improvements to management system
	- [ ] PBR Materials
	- [ ] RenderGraph
		- [ ] Resource "Hot swap" using Watchdogs
- [ ] ***Make it Pretty*** - Minimal Application complete with object rendering and GUI for runtime customization (GLFW + IMGUI)
- [ ] ***Debug-ability*** - Proper internal debugging and profiling tooling
- [ ] ***Hello World III***  - Final steps to a cohesive and extensible core system and architecture (render graphing and improved resource management)
- [ ] ***Make it Fast*** - Multithreading infrastructure with extensibility for new features
- [ ] ***Make it Performant** - Object Instancing and easy optimizations
	- [ ] Renderer Optimization Options
		- [ ] Shadow Maps
		- [ ] Light Baking
- [ ] ***Raycasting??*** - Implementing raycasting would be really fun, and has applications for both the physics and game engine project
- [ ] ***Physics!??*** - Basic physics and rigidbody?
#### Game Engine
- [ ] ***Camera System***
	- [ ] Culling 
	- [ ] Input Capture
- [ ] ***Game Architecture***
	- [ ] Object Instancing
	- [ ] Component-Based System
#### Sim
- [ ] Emulation of particles, electrons and neutrons
- [ ] Complete Electrical simulation 
# Design

## Hello World
<tag id="progress.helloworld"></tag>As outlined in the goals section, this portion of development consists of designing a robust and semi-efficient [[Graphics Pipeline]]. The core of this design stage started with the basics, following a very basic Vulkan pipeline layout just to get the part where we can render a Triangle via VBOs.

After setting up VBOs and IBOs, having simplistic UBOs for easy vector transforms was a logical next step. There I learnt a little about memory mapping, GPU descriptors and alignment (using `alignas(x)` and `#define GLM_FORCE_DEFAULT_ALIGNED_GENTYPES`)

Simple texturing is done by directly copying pixels from a buffer to a texture and using pipeline barriers to mediate synchronization of devices during transitions and r/w ops. Faster I hear -> https://developer.nvidia.com/vulkan-memory-management. Texels can be read directly from shader code, but this is uncommon due to the typical desire to filtering textures beforehand. I liked these images that displayed the need for filtering from vulkan and how the `vkSampler` objects worked, so I've included them in this section. They cover both cases of I) not enough texels for a given set of fragments and II) excess texels for a given set of fragments (especially in repeated sampling)
 
![[vulkanwikianisotropicfiltering.png|368]]![[vulkanwikibilinearfiltering.png|244]]
*\[1] -  (left) showing advantages of anisotropic filtering for excess of texels; (right) showing advantages of bilinear filtering for reduced texel set*
![[vulkanwikisamplertransforms.png|611]]
*\[1] - Additional transformation work done by sampler*

Finished this Section up with some simple depth buffering and 3D vertex descriptions
## Resources
<tag id="progress.resources"></tag>After having a model loaded using everything I'd put together up to that point, I thought it poignant to have simpler model loads, especially if this is to actually be an API capable of hosting a game engine.

Very little of interest in this portion of development. Mostly consists of copy + paste thinking for renderer architecture in vulkan
### Smarter Resources
This is all about reducing friction in resource acquisition and utility as well as following RAII principles and seamless command buffer borrows

(Taken directly from vulkan page on engine development) These are the key points to follow for smart resource management:
1. Caching - for frequently used resources 
2. Reference Counting - to quantify often-used resources and cleanup when discarded
3. Streaming - async loading for bulky resources that shouldn't delay the pipeline

Kind of just copied the architecture vulkan spec demos. It seems pretty wasteful as far as I can tell, but it may be necessary due to how smart pointers will clean up resources "in-flight" on the gpu. I'll revisit this in the future. 
#### Textures
Device management is the biggest pain I've found so far. It's difficult to maintain a `std::unique_ptr` when every vulkan function call needs to query for properties before drawing to an image. Best fix I'd found at this point was daisy-chaining an airtight device struct to query different differences. Pretty gross, but it worked for Returning an image for things like textures seemed nice until I realized each texture object would need to load from a weak pointer every time. Running with dependency injection, though I hope to revisit this. Learned about a service locator which just looks like globals with sprinkles and a bow on top. <-(this has since been reverted back to a simple `unique_ptr` for simplicity and enforcing each factory or render owning class requires a `const VulkanDevice&` for instantiation)
#### Models 
Implementation copies the exact format as textures, as will the following resources for maximum convenience. Dependency injection allows temporary ownership of vulkan objects for interaction between vulkan processes, while maximizing encapsulation. Model resources at this point are dependant on obj file formats. Later down the line, the engine will have support for GLTF and possibly a custom file format and parser...

### Smarter Objects
Heavy resources need be handled by Vulkan for memory mapping and transfers. Objects on the other hand are generally storing resources references and state data. In most given scenes, resources will likely be few, while objects many, they should thus be as fast as possible, in terms of store, add, access, and update.  
#### ECS System
Each entity (object) is a lightweight ID holding class, the registry owns the components and handles smart updates. The registry is a SoA (Struct of Arrays), not an AoS (Array of Structs). This means components are stored contiguously, which allows for vast time optimizations in terms of both SIMD processing and memory access. 

*We first load our resource via resource manager...*
```cpp
auto cow_mesh = resourceManager->LoadResource<Mesh>("cow_mesh", "cow.obj");  
```

*...then load our entities (sharing the resource handle)*
```cpp     
auto cow = registry->create("cow");
cow.attach<Transform>();
cow.attach<MeshComponent>(cow_mesh.Get());

auto bull = registry->create("bull");
bull.attach<Transform>(glm::mat4{
		{1, 0, 0, 0}
	,   {0, 1, 0, 0}
	,   {0, 0, 1, 0}
	,   {-10, 0, -10, 1}
});
bull.attach<MeshComponent>(cow_mesh.Get());
```

*After loading models in, the registry batch updates by **component**, not by **entity***
```cpp
void update(){
	registry->update<Transform>();
}
```
#### Transform Decoupling
In the update loop, if model matrices are updated, then they will recalculated and fed to the shader through a push constant. Push constants in Vulkan are only guaranteed to allow `128 bytes`, so a `64 byte` matrix is perfectly good to pass for every model. They tend to be faster than descriptors, and the byte limit resets after the draw is complete. If a matrix does need an update, it will update like so:

given: 
$rotations=$  $\alpha$, $\beta$, $\gamma$  $translations=$ $x$, $y$, $z$  $scaling=$ $a$, $b$, $c$  $matrix=T$ 

with rotation matrices using radians
$$
M_t(t_x,t_y,t_z) = \begin{bmatrix} 1 & 0 & 0 & t_x \\ 0 & 1 & 0 & t_y \\ 0 & 0 & 1 & t_z \\ 0 & 0 & 0 & 1 \end{bmatrix}
\hspace{1cm}
M_s(s_x,s_y,s_z) = \begin{bmatrix} s_x & 0 & 0 & 0 \\ 0 & s_y & 0 & 0 \\ 0 & 0 & s_z & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}
$$
$$
R_x(\theta)=
\begin{bmatrix}
1 & 0 & 0\\
0 & \cos\theta & -\sin\theta\\
0 & \sin\theta & \cos\theta
\end{bmatrix}
\hspace{1cm}
R_y(\theta)=
\begin{bmatrix}
\cos\theta & 0 & \sin\theta\\
0 & 1 & 0\\
-\sin\theta & 0 & \cos\theta
\end{bmatrix}
\hspace{1cm}
R_z(\theta)=
\begin{bmatrix}
\cos\theta & -\sin\theta & 0\\
\sin\theta & \cos\theta & 0\\
0 & 0 & 1
\end{bmatrix}
$$
we then get the classical interpretation, which will change depending on column vs row major order, and the initial rotation step being dependant on rotation order $x,y,z$ vs $z,y,x$ and so on.
$$
T = 
\begin{bmatrix} 1 & 0 & 0 & t_x \\ 0 & 1 & 0 & t_y \\ 0 & 0 & 1 & t_z \\ 0 & 0 & 0 & 1 \end{bmatrix}
\begin{bmatrix} s_x & 0 & 0 & 0 \\ 0 & s_y & 0 & 0 \\ 0 & 0 & s_z & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}
\begin{bmatrix}
c_\gamma c_\beta &
c_\gamma s_\beta s_\alpha-s_\gamma c_\alpha &
c_\gamma s_\beta c_\alpha+s_\gamma s_\alpha & 0\\
s_\gamma c_\beta &
s_\gamma s_\beta s_\alpha+c_\gamma c_\alpha &
s_\gamma s_\beta c_\alpha-c_\gamma s_\alpha & 0\\
-s_\beta &
c_\beta s_\alpha &
c_\beta c_\alpha & 0\\
0&0&0&1
\end{bmatrix}
$$
GLM makes this very fast but it still takes a while when entities get into the thousands, which is why the engine relies on the ECS for better optimized access and computation, and why we only update the matrices which have changed this frame.

The  will return an identity if the registry finds the entity has no component, this way, entities are all implicitly valid to be rendered, even without a transform. Invalid transforms must be specified.

## Eyeballs
<a id="progress.eyeballs"></a>Implementing cameras from scratch took a lot more time than I thought it would. In the end I followed a lot of the written advice on cameras from Learn OpenGL, linked below

![[learnglcameratransforms1.png|297]]![[learnglcameratransforms3.png|118]]![[learnglcameratransforms4.png|131]]
*\[3] - Rotations along axes, useful for camera local transforms*

given the effects of pitch ($\alpha$) and yaw ($\beta$) on each axis, we can derive the resulting $x,y,z$ coordinates from trig functions:
$$
front = [cos(\alpha) cos(\beta)], [sin(\alpha)], [cos(\alpha) sin(\beta)]
$$
This gives us the front pointing vector, which we can use along side the constant $up$ vector to derive our cross product, the $right$ / $left$ vector. Everything else is fairly straight forward, using my own wrapper over the platform context, camera updates trigger via direct input callbacks. My Implementation for input appears non-standard so this will likely need to change down the road, though it works at present. 

# Handy Resources 
- \[1] - [Vulkan Doc Tutorials](https://docs.vulkan.org/tutorial/latest/00_Introduction.html)
- \[2] - [Vulkan Engine Resource Management](https://docs.vulkan.org/tutorial/latest/Building_a_Simple_Engine/Engine_Architecture/04_resource_management.html#_texture_resource_implementation)
- \[3] - [LearnOpenGL Cameras](https://learnopengl.com/Getting-started/Camera)
- \[4] - [Vulkan Simple Engine](https://github.com/KhronosGroup/Vulkan-Tutorial/blob/main/attachments/simple_engine)