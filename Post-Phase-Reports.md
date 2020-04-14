# Overview
After every phase concludes, a small report will be written here documenting essential changes and design decisions. These reports should aid in giving insights into the code base and ease maintenance efforts in the future.

## Phase 1
### Linear Algebra library
After performing some research it became obvious that a linear algebra library would introduce too much overhead for the gamma project. A lack of support for intrinsic data types outside of some libraries, such as CUBLAS or CUTLASS for CUDA, led us to write custom vector classes that will more closely suit our needs. We expect the overhead for these data types to be fairly minimal, and we will make sure to test this claim later on once the project has advanced further.

### Camera Integration
Integrating a positional camera and primary ray generation proved more challenging than initially thought. The original idea was to adopt the linear transformations that PBRT had implemented into gamma, such that positioning the camera would be a simple task, but this idea turned out to be too complex for our purposes. Instead, the perspective camera has been implemented using a single 4x4 camera-to-world matrix model. When we generate primary rays, the ray origin is projected onto the image plane and the directional vector is transformed into world space using the camera-to-world matrix. As a verification step we replicated an image found in Peter Shirley's _Ray Tracing in One Weekend_ tutorial found [here](https://raytracing.github.io/books/RayTracingInOneWeekend.html#rays,asimplecamera,andbackground), which linearly interpolates the ray's y-direction across the image and compared it to our own implementation. The resulting image can be seen below:

[![test.png](https://i.postimg.cc/mgHGwRZ3/test.png)](https://postimg.cc/QFhP82TV)

The next step will be now to integrate some basic shapes that we can use for adding intersection tests into the renderer.

## Phase 2

### glTF loading
glTF is a royalty-free 3D-scene transmission format by the Khronos Group. It can store complete scenes including geometry (with parent-child relationships), materials, textures, cameras and even animation. We used the [tinyglTF](https://github.com/syoyo/tinygltf) implementation of the specification. tinyglTF is a header-only glTF library that uses Niels Lohmann's json library.

Example files for testing can be exported e.g. from Blender.

In this phase we implemented the basics: Loading objects with name, location, rotation and scale. Cameras are loaded with the fov. Mesh objects are loaded with the geometry. Parent-Child relationships between objects are also loaded.
The glTF loader will be extended regularly to support upcoming features such as materials.

### Shape Interface and Intersection Tests
_Coming soon_

### Random Number Generation
We have created a random number generator using the Permuted Congruential Generator implementation found [here](https://www.pcg-random.org/). This generator was chosen since the implementation is quite simple, with low storage overhead compared to the Mersenne-Twister implementation from the C++ standard library. Another advantage is also the fact that PCG supports multiple streams, which is useful for generating uncorrelated random numbers for each sample per pixel. In the future it will be good to compare the PCG Sampler to low-discrepancy sequence generation algorithms, such as Sobol or Halton, to see how much of an improvement they give. 

