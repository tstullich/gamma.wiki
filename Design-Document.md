# Overview
This is the design document for sunna. A general overview of features and how they are implemented will be given in the following sections. Inspiration will be drawn from the [PBRT v3](http://www.pbr-book.org/) renderer, which has great source material to reference.

# Features
Following is a list of desired features for sunna. The list is flexible and more features can be added in the future:

1. Bounding Volume Hierarchies (SAH kd-tree or TLAS/BLAS)
2. Multiple Importance Sampling (Sobol, PCG, blue noise, etc.)
3. Material support (Diffuse, dielectrics, etc.)
4. Textures and filtering
4. Perspective camera model support and transforms
5. Different types of light support (Area, Distant, Infinite)
3. Volumetrics (Homogenous and heterogeneous volumes)

# Technologies
Sunna's rendering engine will be implemented using [CUDA 10.2](https://docs.nvidia.com/cuda/) to maximize the parallel processing workload of NVIDIA GPUs. The scene description format will be designed to conform to the [glTF](https://www.khronos.org/gltf/) specification for asset management.
