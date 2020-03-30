# Overview
This is the design document for sunna. A general overview of features and how they are implemented will be given in the following sections. Inspiration will be drawn from the [PBRT v3](http://www.pbr-book.org/) renderer, which has great source material to reference.

# Features
Following is a list of desired features for sunna. The list is flexible and more features can be added in the future:

1. Flexible rendering layer (real-time or offline)
2. Bounding Volume Hierarchies (SAH kd-tree or TLAS/BLAS)
3. Multiple Importance Sampling (Sobol, PCG, blue noise, etc.)
4. Material support (Diffuse, dielectrics, etc.)
5. Textures and filtering
6. Perspective camera model support and transforms
7. Different types of light support (Area, Distant, Infinite)
8. Volumetrics (Homogenous and heterogeneous volumes)

# Technologies
Sunna's rendering engine will be implemented using [CUDA 10.2](https://docs.nvidia.com/cuda/) to maximize the parallel processing workload of NVIDIA GPUs. The scene description format will be designed to conform to the [glTF](https://www.khronos.org/gltf/) specification for asset management.
