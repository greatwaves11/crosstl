# CrossTL translation matrix: Metal to Mojo

Measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 94.8 %: 256 supported, 11 refused, 3 wrong, 0 untested.

## Gaps

<details>
<summary>14 gaps: 11 refused, 3 wrong</summary>

Wrong, by cause:

- `'UInt32' does not implement the '__call__' method`: `pow`
- `invalid call to '_crossgl_vec3_splat_i32': value passed to 's' cannot be converted from 'SIMD[.int32, N]' to 'Int32'`: `clz`
- `invalid call to '_crossgl_vec3_splat_u32': value passed to 's' cannot be converted from 'SIMD[.int32, N]' to 'UInt32'`: `ctz`

Refused, by diagnostic:

- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'atomicThreadFence', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]` (5): `atomic_fetch_add`, `atomic_fetch_max`, `atomic_fetch_min`, `atomic_load`, `atomic_store`
- `project.translate.mojo-refused: MojoRefusal: Unsupported atomicMax for Mojo codegen; scalar integer target required: uint64` (2): `atomic_max`, `atomic_max_explicit`
- `project.translate.mojo-refused: MojoRefusal: Unsupported atomicMin for Mojo codegen; scalar integer target required: uint64` (2): `atomic_min`, `atomic_min_explicit`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'fabs', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `fabs`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'workgroupExecutionBarrier', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `threadgroup_barrier`

</details>
