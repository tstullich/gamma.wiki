# Overview
This is the design document for the path tracer. A general overview of the path tracer's features and how they are implemented will be given in the following sections. Inspiration will be drawn from the [PBRT v3](http://www.pbr-book.org/) renderer, which contains a lot of good reference material, as well as other established open source renderers. This document mainly serves as a reference and repository for planned features and its contents should not be treated as a future-proof.

_As this is mainly a side project, the authors of this renderer do not assume any responsibility for the claims made in this document._

# Motivation
The goal of this project is to create a path tracer which incorporates modern parallel computing APIs and computer graphics techniques, in order to render images which are as photo-realistic as possible. The renderer should be able to handle arbitrary scene parameters and display its output in two different modes. The first mode is a standard, non-interactive offline rendering mode, which will output single images to permanent storage. The second mode is a real-time front-end, that allows for a limited degree of interactivity between the user and the scene. Due to the naturally parallel nature of ray tracing algorithms, a large focus on performance should be given during the implementation.

# Features
The following list describes the planned features for our path tracer. This list is flexible and more features can be added or removed in the future:

1. Flexible rendering layer (real-time or offline)
2. Bounding Volume Hierarchies (SAH kd-tree or TLAS/BLAS)
3. Multiple Importance Sampling (Sobol, PCG, blue noise, etc.)
4. Material support (Diffuse, dielectrics, etc.)
5. Environment mapping
6. Textures and filtering
7. Perspective camera model support and geometric transforms
8. Different types of light support (Area, Distant, Infinite)
9. Volumetrics (Homogenous and heterogeneous volumes)

# Technologies/Dependencies
This section will list what kind of external tools and libraries will be used in order to implement the features described in the previous section. These dependencies will either be included as submodules or

1. [CUDA 10.2](https://docs.nvidia.com/cuda/) - For parallelizing the rendering passes.
2. [glTF](https://www.khronos.org/gltf/) - Scene description and asset management.
3. [OpenImageIO](https://github.com/OpenImageIO/oiio) - For loading textures and saving images in various formats.
4. [GLM](https://glm.g-truc.net/0.9.8/index.html) - Used for linear algebra operations.
5. [Vulkan](https://www.khronos.org/vulkan/) - Presentation layer for the real-time rendering mode.
5. [Dear ImGUI](https://github.com/ocornut/imgui) - Immediate mode GUI for the real-time rendering mode.

Some of these dependencies will be bundled directly with _gamma's_ source code, but others will be required by the user to be installed ahead of time. The README will inform users which dependencies are needed before compilation.

# Design
This section will describe how individual features were implemented. As more features are added to _gamma_ this section will be updated accordingly.