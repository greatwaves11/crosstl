# CrossTL translation matrix: Rust to SPIR-V

Measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.0 %: 478 supported, 9 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>10 gaps: 9 refused, 1 wrong</summary>

Wrong, by cause:

- `line N: OpLoad Result Type <id> 'N[%_arr_uint_int_1]' does not match Pointer <id> 'N[%gl_SampleMaskIn]'s type.`: `sample-mask-input`

Refused, by diagnostic:

- `project.translate.vulkan-geometry-stream-unsupported: GeometryStreamUnsupportedError: geometry entry point parameter '<probe>' (no system value) is neither the input primitive, the output stream, SV_GSInstanceID nor SV_PrimitiveID; vulkan geometry shaders write vertices through stage outputs and EmitVertex() (target vulkan) [project.translate.vulkan-geometry-stream-unsupported]` (3): `emit_stream_vertex`, `end_primitive`, `end_stream_primitive`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: inline assembly 'asm!' is written for one instruction set, and CrossGL has no inline assembly (target cgl) [project.translate.rust-import-unsupported]` (2): `texel-buffer`, `texture-1d-array`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: workgroup memory '<probe>' passed to 'exchange': CrossGL passes it as an inout copy, which neither sees nor keeps the other invocations' writes (target cgl) [project.translate.rust-import-unsupported]`: `shared-memory-in-helper`
- `project.translate.vulkan-geometry-stream-unsupported: GeometryStreamUnsupportedError: geometry entry point parameter '<probe>' (no system value) is neither the input primitive, the output stream, SV_GSInstanceID nor SV_PrimitiveID; vulkan geometry shaders write vertices through stage outputs and EmitVertex() (target vulkan) [project.translate.vulkan-geometry-stream-unsupported]`: `emit_vertex`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: Unknown type None, using float as default; Could not find member zx in float; Unknown type None, using float as default; Could not find member zx in float; Could not find member y in float; Operand of '*' has no value: d.y (target vulkan) [project.translate.vulkan-l`: `expression-swizzle`
- `project.translate.vulkan-unsized-array-unsupported: UnsizedArrayUnsupportedError: unsized array '<probe>' is a parameter: only a storage buffer's last member or an array of resources may omit its element count (HLSL allows unsized arrays only for resources, MSL array bounds are constant expressions, and GLSL and WGSL allow runtime-sized arrays only as the last member of a storage blo`: `buffer-in-helper`

</details>
