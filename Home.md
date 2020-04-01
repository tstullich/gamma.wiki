# Overview
Welcome! The purpose of this wiki is to provide a centralized knowledge base for this project. For an introduction to the planned design and features of this path tracer, please take a look at the [Design Document](https://github.com/tstullich/gamma/wiki/Design-Document). Below you will find a timeline split into multiple phases, which serve as rough estimations targets for minor releases. As this project expands, more details will be provided in this wiki, so please check back periodically.

# Implementation Timeline
The project's timeline is divided into multiple phases. The tasks are allocated in such a way that the completion of any given phase marks a certain milestone. This milestone will be described for each phase. There is no requirement of

## Phase 1
- [ ] Research linear algebra library
- [ ] Integration of external dependencies (OpenImageIO)
- [ ] Basic random number generator
- [ ] Perspective Camera
- [ ] Primary ray generation
- [ ] Buffer object for data I/O on the CPU or GPU

Milestone: The camera can be used to generate primary rays from the image plane, which can then be saved to a PNG image.

## Phase 2
- [ ] Ray-triangle intersection test
- [ ] Mesh loading
- [ ] Bounding Volume Hierarchy

Milestone: Meshes consisting of triangles can be loaded and placed into the scene. The BVH can then assist the acceleration of the ray-triangle intersection test.

## Phase 3
- [ ] Sobol sequence generator
- [ ] Area lights
- [ ] Shape interface for geometric primitives
- [ ] BRDF and BSDF interface

Milestone: 

## Phase 4
- [ ] Materials support
- [ ] Texture support
- [ ] Expand light types
- [ ] Environment mapping

Milestone: This milestone will be significant in that a majority of features are now complete for a complete path tracer. Gamma should be able to render fairly complex scenes at this point and can be considered a _Minimum Viable Product_ (MVP).

## Phase 5
_TBD_

# Contributing
If you have any ideas or would like to contribute code to this project, please do not hesitate to do so. For any questions please contact the project's owners.

