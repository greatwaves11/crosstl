# CrossTL translation matrix: WGSL to Mojo

Measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.8 %: 226 supported, 0 refused, 5 wrong, 0 untested.

## Gaps

<details>
<summary>5 gaps: 0 refused, 5 wrong</summary>

Wrong, by cause:

- `invalid call to '__lshift__': value passed to 'rhs' cannot be converted from 'SIMD[.uint32, N]' to 'SIMD[.int32, N]'`: `vector-shift`
- `invalid call to '__rshift__': value passed to 'rhs' cannot be converted from 'SIMD[.uint32, N]' to 'SIMD[.int32, N]'`: `integer-vector-arithmetic`
- `invalid call to '_crossgl_vec3_splat_u32': value passed to 's' cannot be converted from 'SIMD[.int32, N]' to 'UInt32'`: `countTrailingZeros`
- `invalid call to 'asuint': value passed to 'value' cannot be converted from 'SIMD[.int32, N]' to 'UInt32'`: `countLeadingZeros`
- `use of unknown declaration 'float'`: `array-of-arrays`

</details>
