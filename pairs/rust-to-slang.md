# CrossTL translation matrix: Rust to Slang

Measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature Slang has too straight to Slang, and slangc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.6 %: 479 supported, 5 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>7 gaps: 5 refused, 2 wrong</summary>

Wrong, by cause:

- `error[E30013]: invalid subscript expression: no subscript declarations found for type 'initializer list'`: `expression-swizzle`
- `error[E30701]: type 'uint[N]' is not valid for system value semantic 'SV_Coverage'; expected 'uint'`: `sample-mask`

Refused, by diagnostic:

- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: inline assembly 'asm!' is written for one instruction set, and CrossGL has no inline assembly (target cgl) [project.translate.rust-import-unsupported]` (2): `texel-buffer`, `texture-1d-array`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: the macro 'spirv_std::debug_printf!' has no CrossGL translation: its expansion is not known to the importer (target cgl) [project.translate.rust-import-unsupported]`: `debug_printf!`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: workgroup memory '<probe>' passed to 'exchange': CrossGL passes it as an inout copy, which neither sees nor keeps the other invocations' writes (target cgl) [project.translate.rust-import-unsupported]`: `shared-memory-in-helper`
- `project.translate.slang-refused: SlangRefusal: Unsupported gl_SampleMaskIn stage parameter semantic for Slang codegen; expected uint type`: `sample-mask-input`

</details>
