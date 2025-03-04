The CCCL team plans breaking changes carefully and only conducts them at major releases. The CCCL 2.8 release came with many deprecations to prepare for the breaking changes conducted in CCCL 3.0. This page summarizes the changes and helps migrating from CCCL 2.x to CCCL 3.0.

See also the [list of all deprecated APIs in CCCL 2.8](#3700) and the [list of breaking changes in CCCL 3.0](#101).

# Removed macros

* `THRUST_STATIC_ASSERT(expr)`: Use `static_assert(expr)` instead
* `THRUST_HOST_BACKEND`: Use `THRUST_HOST_SYSTEM` instead
* `THRUST_TUNING_ARCH`: No direct replacement. Use compiler-specific `__CUDA_ARCH__` (nvcc) or  `__NVCOMPILER_CUDA_ARCH__` (nvc++) instead
* `CUB_MAX(a, b)`: Use the `cuda::std::max(a, b)` function instead
* `CUB_MIN(a, b)`: Use the `cuda::std::min(a, b)` function instead
* `CUB_QUOTIENT_FLOOR(a, b)`: Use plain integer division `a / b` instead
* `CUB_QUOTIENT_CEILING(a, b)`: Use `cuda::ceil_div(a, b)` instead
* `CUB_ROUND_UP_NEAREST(a, b)`: Use `cuda::round_up(a, b)` instead
* `CUB_ROUND_DOWN_NEAREST(a, b)`: Use `cuda::round_down(a, b)` instead
* `CUDA_CUB_RET_IF_FAIL`: No replacement

# Removed functions and classes

* `thrust::optional<T>`: Use `cuda::std::optional<T>` instead.
* `cub::SHR_ADD`: No replacement
* `cub::SHL_ADD`: No replacement
* `cub::BFI`: No replacement
* `cub::IADD3`: No replacement
* `cub::PRMT`: Use `cuda::ptx::prmt()` instead
* `cub::BAR`: No replacement
* `cub::CTA_SYNC`: Use `__syncthreads()` instead
* `cub::CTA_SYNC_AND`: Use `__syncthreads_and()` instead
* `cub::CTA_SYNC_OR`: Use `__syncthreads_or()` instead
* `cub::WARP_SYNC`: Use `__syncwarp()` instead
* `cub::WARP_ANY`: Use `__any_sync()` instead
* `cub::WARP_ALL`: Use `__all_sync()` instead
* `cub::WARP_BALLOT`: Use `__ballot_sync()` instead
* `cub::SHFL_IDX_SYNC`: Use `__shfl_sync()` instead
* `cub::FMUL_RZ`: No replacement
* `cub::FFMA_RZ`: No replacement
* `cub::ThreadTrap()`: Use `cuda::std::terminate()` instead
* `cub::LaneId()`: Use `cuda::ptx::get_sreg_laneid()` instead
* `cub::WarpId()`: Use `cuda::ptx::get_sreg_warpid()` instead
* `cub::LaneMaskLt()`: Use `cuda::ptx::get_sreg_lanemask_lt()` instead
* `cub::LaneMaskLe()`: Use `cuda::ptx::get_sreg_lanemask_le()` instead
* `cub::LaneMaskGt()`: Use `cuda::ptx::get_sreg_lanemask_gt()` instead
* `cub::LaneMaskGe()`: Use `cuda::ptx::get_sreg_lanemask_ge()` instead
* `cub::RegBoundScaling`: No replacement
* `cub::MemBoundScaling`: No replacement



