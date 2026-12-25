# CrossTL translation matrix: SPIR-V to Mojo

Measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native SPIR-V probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 95.1 %: 234 supported, 12 refused, 0 wrong, 2 untested.

## Gaps

<details>
<summary>12 gaps: 12 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (<feature>: uint) has no Mojo spelling; only uniform values, textures, samplers, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variabl` (4): `local-invocation-index`, `local-invocation-index-in-helper`, `subgroup-invocation-id`, `subgroup-invocation-id-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (<feature>: uint) has no Mojo spelling; only uniform values, textures, samplers, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, whic` (4): `num-subgroups`, `num-subgroups-in-helper`, `subgroup-size`, `subgroup-size-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (<feature>: uint) has no Mojo spelling; only uniform values, textures, samplers, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, which` (2): `subgroup-id`, `subgroup-id-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo has no global variables, so a variable declared outside a function (<feature>: uint3) has no Mojo spelling; only uniform values, textures, samplers, storage buffers of a runtime-sized array and HLSL structured and byte-address buffers, which become kernel arguments, private variables, wh` (2): `num-workgroups`, `num-workgroups-in-helper`

</details>

<details>
<summary>2 untested: type 2</summary>

- `slangc or spirv-dis is not installed` (2): `pointer-arithmetic`, `pointer-local`

</details>
