<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# HIP

Measured on commit [`e79ac6d`](https://github.com/CrossGL/crosstl/commit/e79ac6d81b359864e86c7a8eefd5fe5f447fb7a4) at 2026-12-25T07:26:27Z (CrossTL 3.9.2) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/hip.rst) describes how CrossTL translates HIP.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 582 | 0 | 0 | 0 | compile-only | hipcc (HIP version: 5.7.31921-0) |
| input | 99.8 % | 581 | 0 | 1 | 0 | compile-only | hipcc (HIP version: 5.7.31921-0) |

## Feature lists

- [LLVM 17.0.6 device-side HIP math functions and intrinsics](https://github.com/llvm/llvm-project/blob/6009708b4367171ccdbf4b5905cb6a803753fe18/clang/lib/Headers/__clang_hip_math.h), pinned at `6009708b4367`
- [ROCm 5.7.1 HIP atomic functions](https://github.com/ROCm/clr/blob/1949b1621a802ffb1492616adbae6154bfbe64ef/hipamd/include/hip/amd_detail/amd_hip_atomic.h), pinned at `1949b1621a80`
- [ROCm 5.7.1 HIP device functions (integer intrinsics, conversions, barriers)](https://github.com/ROCm/clr/blob/1949b1621a802ffb1492616adbae6154bfbe64ef/hipamd/include/hip/amd_detail/amd_device_functions.h), pinned at `1949b1621a80`
- [ROCm 5.7.1 HIP warp shuffles and lane permutes](https://github.com/ROCm/clr/blob/1949b1621a802ffb1492616adbae6154bfbe64ef/hipamd/include/hip/amd_detail/amd_warp_functions.h), pinned at `1949b1621a80`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 31/31 | 31/31 |
| control-flow | 60/60 | 60/60 |
| function | 361/361 | 361/361 |
| operator | 34/34 | 34/34 |
| resource | 47/47 | 47/47 |
| stage | 1/1 | 1/1 |
| type | 48/48 | 47/48 |

## Translation pairs

The cells of the translation matrix that translate HIP straight to another language or another language straight to it, measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| HIP | CUDA | [99.8 %](../pairs/hip-to-cuda.md) | 546 | 0 | 1 | 0 | compile-only |
| HIP | GLSL ES | [100.0 %](../pairs/hip-to-gles.md) | 256 | 0 | 0 | 2 | compile-only |
| HIP | GLSL | [100.0 %](../pairs/hip-to-glsl.md) | 292 | 0 | 0 | 0 | yes |
| HIP | HLSL | [100.0 %](../pairs/hip-to-hlsl.md) | 277 | 0 | 0 | 0 | yes |
| HIP | Metal | [99.6 %](../pairs/hip-to-metal.md) | 274 | 0 | 1 | 0 | compile-only |
| HIP | Mojo | [90.9 %](../pairs/hip-to-mojo.md) | 260 | 24 | 2 | 0 | compile-only |
| HIP | Rust | [97.1 %](../pairs/hip-to-rust.md) | 269 | 6 | 2 | 2 | yes |
| HIP | Slang | [100.0 %](../pairs/hip-to-slang.md) | 300 | 0 | 0 | 0 | yes |
| HIP | SPIR-V | [97.7 %](../pairs/hip-to-spirv.md) | 297 | 7 | 0 | 0 | yes |
| HIP | WGSL | [100.0 %](../pairs/hip-to-wgsl.md) | 236 | 0 | 0 | 0 | yes |
| CUDA | HIP | [99.8 %](../pairs/cuda-to-hip.md) | 546 | 0 | 1 | 0 | compile-only |
| GLSL ES | HIP | [100.0 %](../pairs/gles-to-hip.md) | 254 | 0 | 0 | 2 | compile-only |
| GLSL | HIP | [100.0 %](../pairs/glsl-to-hip.md) | 260 | 0 | 0 | 0 | compile-only |
| HLSL | HIP | [100.0 %](../pairs/hlsl-to-hip.md) | 252 | 0 | 0 | 0 | compile-only |
| Metal | HIP | [100.0 %](../pairs/metal-to-hip.md) | 292 | 0 | 0 | 0 | compile-only |
| Mojo | HIP | [87.0 %](../pairs/mojo-to-hip.md) | 207 | 29 | 2 | 0 | compile-only |
| OpenCL C | HIP | [100.0 %](../pairs/opencl-to-hip.md) | 258 | 0 | 0 | 0 | compile-only |
| Rust | HIP | [98.5 %](../pairs/rust-to-hip.md) | 265 | 4 | 0 | 1 | compile-only |
| Slang | HIP | [99.3 %](../pairs/slang-to-hip.md) | 268 | 2 | 0 | 0 | compile-only |
| SPIR-V | HIP | [100.0 %](../pairs/spirv-to-hip.md) | 265 | 0 | 0 | 2 | compile-only |
| WebGL | HIP | [0.0 %](../pairs/webgl-to-hip.md) | 0 | 178 | 0 | 0 | compile-only |
| WGSL | HIP | [97.4 %](../pairs/wgsl-to-hip.md) | 226 | 6 | 0 | 0 | compile-only |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Input

Wrong, by cause ([open bug issues](https://github.com/CrossGL/crosstl/issues?q=is:issue%20is:open%20label:coverage%20label:bug%20label:backend:hip%20label:direction:input)):

- `no matching function for call to 'make_float2'`: `constant-expression`
