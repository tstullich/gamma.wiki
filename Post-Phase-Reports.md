# Overview
After every phase concludes, a small report will be written here documenting essential changes and design decisions. These reports should aid in giving insights into the code base and ease maintenance efforts in the future.

## Phase 1
### Linear Algebra library
After performing some research it became obvious that a linear algebra library would introduce too much overhead for the gamma project. A lack of support for intrinsic data types outside of some libraries, such as CUBLAS or CUTLASS for CUDA, led us to write custom vector classes that will more closely suit our needs. We expect the overhead for these data types to be fairly minimal, and we will make sure to test this claim later on once the project has advanced further.