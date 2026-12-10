# TDesign Mobile Stepper integer-input reproduction

This records the real `Stepper` component using identical input cases and dependencies. The original source is Tencent/tdesign-react at `6469d434c22280404a8310af7f8ec4f71ead83d0`; its common submodule is at `c05b0bb0b48fdff23a51d94196aebd61bb40e27e`. The candidate changes only the negative-sign stage of `formatNumber` to use the result of the preceding decimal stage.

| Props and input | Original input / onChange | With the fix |
| --- | --- | --- |
| `integer=true`, `min=-10`, type `-1.5` | `-1.5` / `-1.5` | `-1` / `-1` |
| `integer=true`, `min=-10`, type `1.5` | `1` / `1` | `1` / `1` |
| `integer=false`, `min=-10`, type `-1.5` | `-1.5` / `-1.5` | `-1.5` / `-1.5` |

The two screenshots show these three cases. `native-browser-proof.json` retains the observed input and callback values, browser version, original/candidate helper hashes and screenshot hashes. Both runs produced no page errors or external requests. The screenshots use a small explanatory wrapper around the original component. They do not establish a full component-library, build or browser-matrix pass.
