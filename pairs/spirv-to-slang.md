# CrossTL translation matrix: SPIR-V to Slang

Measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native SPIR-V probe whose feature Slang has too straight to Slang, and slangc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.6 %: 485 supported, 2 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>2 gaps: 2 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.slang-refused: SlangRefusal: Slang geometry stage must declare at most one stream output parameter`: `geometry-streams`
- `project.translate.slang-refused: SlangRefusal: Unsupported gl_SampleMaskIn stage parameter semantic for Slang codegen; expected uint type`: `sample-mask-input`

</details>
