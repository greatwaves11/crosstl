# CrossTL translation matrix: WGSL to CUDA

Measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature CUDA has too straight to CUDA, and nvcc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.4 %: 223 supported, 6 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>6 gaps: 6 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'float[N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target cuda) [project.translate.array-constructor-unsupported]` (4): `barrier-in-loop`, `shared-2d-array`, `shared-memory`, `shared-memory-in-helper`
- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'Pair[N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target cuda) [project.translate.array-constructor-unsupported]`: `shared-struct-array`
- `project.translate.array-constructor-unsupported: ArrayConstructorUnsupportedError: array constructor 'vec4[N]' is assigned to an array; the target builds arrays only in declarations and aggregate initializers, so the value cannot be built where the source builds it (target cuda) [project.translate.array-constructor-unsupported]`: `shared-vector-array`

</details>
