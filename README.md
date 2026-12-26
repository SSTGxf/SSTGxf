# SSTG

<p align="center">
  <img src="https://img.shields.io/badge/FOCUS-Graphics-17b8a6?style=for-the-badge" alt="FOCUS Graphics" />
  <img src="https://img.shields.io/badge/RESEARCH-Compute-64748b?style=for-the-badge" alt="RESEARCH Compute" />
  <img src="https://img.shields.io/badge/AI-Biology-2563eb?style=for-the-badge" alt="AI Biology" />
  <img src="https://img.shields.io/badge/BASE-Alberta-22c55e?style=for-the-badge" alt="BASE Alberta" />
</p>

Self-taught developer from Alberta, Canada. I work on low-level graphics, hardware compatibility, reverse engineering, performance engineering and computational biology.

> "if the math doesnt compute in my head, it wont on pc"

## Latest benchmark · [ZERO](https://github.com/SSTGxf/Zero#ryzen-7-3800x-results)

I built a Windows x64 profiler to see how thread placement affects my Ryzen 7 3800X. In a register-only FP32 FMA test, eight workers beat sixteen in all three runs, reaching **1.078 TFLOPS**. Next I'm testing how much of that throughput carries over to matrix multiplication.

## Current research & development

- Extending the useful life of older GPUs through graphics backends, driver research and hardware-specific optimization.
- Building compatibility layers and runtime tools for console software.
- Developing Catalyst, an evidence-driven software optimization engine.
- Experimenting with independent biological language models, simulation and GPU compute.
- Building development tools to make complex engineering projects easier to maintain.

## Graphics, drivers & compatibility

| Project | Focus |
| --- | --- |
| [DX11-Shift-Engine](https://github.com/SSTGxf/DX11-Shift-Engine) | Direct3D 11 renderer and launcher integration for Shift Engine |
| [Pinyon-FH1Reimagined-DX11-Backend](https://github.com/SSTGxf/Pinyon-FH1Reimagined-DX11-Backend) | Feature-level 11_0 backend for FH1 recompilation; GTX 570 target |
| [Ferrox / GTX-570-Driver](https://github.com/SSTGxf/GTX-570-Driver) | Experimental Fermi driver development and diagnostics |
| [Pinyon-NFG](https://github.com/SSTGxf/Pinyon-NFG) | Experimental frame generation |
| [SplitFrame Studio / Mirage](https://github.com/SSTGxf/SplitFrame-) | Experimental external dual-GPU frame interpolation for legacy GPUs; D3D11, Fermi-native generation and ETW display verification |
| [AMD-Overhaul-Azimuth](https://github.com/SSTGxf/AMD-Overhaul-Azimuth-) | AMD RDNA optimization and D3D12 proxy experiments |
| [ScarlettCompat](https://github.com/SSTGxf/ScarlettCompat) | Xbox Series compatibility layer research |
| [SplatLauncher](https://github.com/SSTGxf/SplatLauncher) | Static ARM64 recompilation runtime and launcher |

## Computational biology & GPU research

| Project | Focus |
| --- | --- |
| [BioLLM](https://github.com/SSTGxf/BioLLM) | Sinclair biological knowledge model and Yamanaka predictive modeling research |
| [BioCompute-RDNA](https://github.com/SSTGxf/BioCompute-RDNA) | Biological compute workloads and RDNA-specific acceleration research |

## Developer & system tools

| Project | Focus |
| --- | --- |
| [ZERO](https://github.com/SSTGxf/Zero) | Zen 2 CPU profiling, core-to-core latency and AVX2/FMA benchmarks |
| [Catalyst](https://github.com/SSTGxf/Catalyst) | Automated build, benchmarking, profiling and experimental optimization framework |
| [Architect](https://github.com/SSTGxf/Architect) | Repository and software engineering tooling |
| [IOSTaskMan](https://github.com/SSTGxf/IOSTaskMan) | iPhone system monitoring and developer connectivity experiments |

## Technology

C++20 · AVX2/FMA · Python · HLSL · Swift · CMake · Direct3D 11/12 · Vulkan · Metal · GPU architecture · reverse engineering · console internals · performance profiling

**Hardware testbeds:** AMD Radeon RX 5700 XT (RDNA1), EVGA GeForce GTX 570 (Fermi, 1.28 GB), AMD Ryzen 7 3800X.

Most projects are experimental and in active development. Repository documentation and reproducible test results are the source of truth for current functionality.
