# CrossTL translation matrix: SPIR-V to WGSL

Measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native SPIR-V probe whose feature WGSL has too straight to WGSL, and naga checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.7 %: 376 supported, 1 refused, 0 wrong, 1 untested.

## Gaps

<details>
<summary>1 gaps: 1 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.wgsl-wide-integer-unsupported: WideIntegerUnsupportedError: wgsl output cannot write a N-bit integer where the type of the value is not known: WGSL has no N-bit integer type (WGSL section N.N.N) (target wgsl) [project.translate.wgsl-wide-integer-unsupported]`: `unsigned-switch`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `OpGroupNonUniformElect`

</details>
