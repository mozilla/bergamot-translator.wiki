

## 18 August, 2021

Currently, we can't compile a non-simd variant of bergamot => Wasm simd support is needed in browsers to run bergamot.
Status of wasm simd support on various browsers is as follows ([Reference](https://github.com/WebAssembly/simd/blob/main/proposals/simd/ImplementationStatus.md)):

### Firefox

1. Arm64 platform
2. x86 and x86_64 platforms with at least SSE4.1 (wasm simd is disabled for < SSE4.1)

### Google Chrome

1. Arm64 and Arm32 platforms
2. x86 and x86_64 platforms

### Safari
Unsupported