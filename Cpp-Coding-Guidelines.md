## General

1. Always use entities from `cuda::std::` over `std::`. They work in host and device code, work with NVRTC, and help testing our implementation.
1. Use [CCCL internal macros](https://nvidia.github.io/cccl/cccl/development/macro.html) over compiler/vendor-specific keywords in implementation headers. E.g., use `_CCCL_HOST_DEVICE ` instead of `__host__ __device_`, or `_CCCL_FORCEINLINE` over `__forceinline`. Generally, prefer `_CCCL_HOST_API` and `_CCCL_DEVICE_API` for any function inside CCCL. Examples and documentation must not use these macros and should support vendor attributes and keywords instead. Tests should only use macros if they are strictly required for the test to work. For instance, `_CCCL_HOST_DEVICE` may be required for tests targeting non-CUDA backends. 
1. Fully qualify any reference to a libcu++ entity in any C++ library header with `::cuda::std::`, `::cuda::`, etc. This avoids ambiguities when users define namespaces called `cuda` themselves. Use just `cuda::std::` etc. in examples, tests and documentation.
1. Fully qualify any references to a host standard library entity in any C++ library header with `::std::`. This avoids ambiguities with entities from `::cuda::std::`. Use just `std::` in examples, tests and documentation.
1. Doxygen comments should start with `//!`
1. In documentation comments, we prefer the use of `@c` when referring to code entities and `@brief` and so on for doxygen commands
1. Macros for function attributes, like `_CCCL_HOST_DEVICE`, should be ordered before declaration specifiers like `constexpr` or `static`
1. Include libcu++ detail headers (starting with `__`) also in downstream projects (like CUB, Thrust, etc.) to reduce compile time. In tests and examples, always prefer the public headers.
1. Comments should express what the code cannot say. They complement code. Before writing an explanatory comment, consider whether refactoring the code could allow the code to express the same. This avoids code and comments getting out of sync.
1. Do not mark kernels with `__global__` but with `_CCCL_KERNEL_ATTRIBUTES`


libcu++
-------

1. Always fully qualify function calls, even to functions in the same namespace. This avoids ADL.
1. Defaulted constructors should be marked with `_CCCL_HIDE_FROM_ABI`
1. libcu++ headers like `<cuda/foo>` are strict supersets of `<cuda/std/foo>` and thus always include the corresponding `<cuda/std/...>` header.


CUB and Thrust
--------------

1. All user-defined names for entities should use `snake_case`, except for template parameters, which use `PascalCase`, and macros, which use `ALL_CAPS`.
1. Entities in the public API may continue to use `PascalCase`.


CUB
---

1. Unit tests must use `c2h::[host|device]_vector` as containers over Thrust vectors, since they handle OOM conditions gracefully on some testing systems.
1. Header files use `.cuh` as file extension


Thrust
------

1. Header files use `.h` as file extension


## Licensing

CCCL uses a mix of different licenses for historical reasons.

1. Any net new file should be licensed under Apache-2.0 WITH LLVM-exception.
1. For files with license headers, strongly prefer a 2-line SPDX header like:

```
// SPDX-FileCopyrightText: Copyright (c) 2026, NVIDIA CORPORATION & AFFILIATES. All rights reserved.
// SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception
```
