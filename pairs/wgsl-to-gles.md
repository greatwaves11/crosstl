# CrossTL translation matrix: WGSL to GLSL ES

Measured on commit [`4209bb3`](https://github.com/CrossGL/crosstl/commit/4209bb3537fb7e18fe224b5079021028c9d34ae3) at 2026-12-25T06:56:53Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature GLSL ES has too straight to GLSL ES, and glslangValidator checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 367 supported, 0 refused, 0 wrong, 2 untested.

## Gaps

<details>
<summary>2 untested: function 1, graphics 1</summary>

- `the target's own probe is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_EXT_clip_cull_distance`: `clip-distance`
- `untested in the wgsl input row: the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>
