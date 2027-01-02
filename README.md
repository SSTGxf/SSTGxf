# SSTG

<p align="center">
  <img src="https://img.shields.io/badge/FOCUS-Graphics-17b8a6?style=for-the-badge" alt="FOCUS Graphics" />
  <img src="https://img.shields.io/badge/RESEARCH-Compute-64748b?style=for-the-badge" alt="RESEARCH Compute" />
  <img src="https://img.shields.io/badge/AI-Biology-2563eb?style=for-the-badge" alt="AI Biology" />
  <img src="https://img.shields.io/badge/BASE-Alberta-22c55e?style=for-the-badge" alt="BASE Alberta" />
</p>

Self-taught developer from Alberta, Canada. I work on low-level graphics, hardware compatibility, reverse engineering, performance engineering and computational biology.

> "if the math doesnt compute in my head, it wont on pc"

## Engineering portfolio

**[View my technical portfolio and QA evidence](https://sstgxf.github.io/#career-evidence)** — documented tests, source code, raw benchmark links, architecture, and explicit limitations. Based in Alberta, Canada; interested in junior software QA, performance testing, GPU compute and developer tooling opportunities.

| Selected work | Evidence |
| --- | --- |
| [Catalyst](https://github.com/SSTGxf/Catalyst) | Isolated Git revisions, repeated benchmarks, correctness and regression gates, reviewable optimization patches. |
| [BioCompute-RDNA](https://github.com/SSTGxf/BioCompute-RDNA) | Native Vulkan compute and transformer training; [Apex 4.1 physical validation](https://github.com/SSTGxf/BioCompute-RDNA/blob/main/docs/RDNA2-VALIDATION-20261228.md), with V4.2 hardware qualification still pending. |
| [ReXGlue-based DX11 backend](https://github.com/SSTGxf/Skate-2-DX11-Backend-) | [Physical GTX 570 and RX 5700 XT results](https://github.com/SSTGxf/Skate-2-DX11-Backend-/blob/main/README.md#direct3d-11-test-results), frame-time tails and GPU transfer diagnostics. Experimental community fork. |
| [Trinity Network](https://github.com/SSTGxf/Trinity-Network) | Local tested worker orchestration, authenticated pairing, artifact verification and fault handling. Physical cluster qualification remains open. |
| [ZERO](https://github.com/SSTGxf/Zero) | CPU SIMD, thread placement, matrix workload benchmarking and FP64 parity. |

My workflow emphasizes reproducible baselines, explicit acceptance criteria, review of AI-assisted changes, and documenting what has and has not been demonstrated. Upstream and collaborator results are attributed where applicable.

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
| [DX11-Shift-Engine](https://github.com/SSTGxf/DX11-Shift-Engine) | Integrates a Direct3D 11 renderer and launcher with Shift Engine for Forza Horizon. |
| [Pinyon FH1 DX11 Backend](https://github.com/SSTGxf/Pinyon-FH1Reimagined-DX11-Backend) | Targets the GTX 570 with a Direct3D 11 backend for the recompiled Forza Horizon 1. |
| [Ferrox / GTX-570-Driver](https://github.com/SSTGxf/GTX-570-Driver) | Investigates how Windows initializes the GTX 570 and detects connected displays. |
| [Pinyon-NFG](https://github.com/SSTGxf/Pinyon-NFG) | Uses a neural model to generate intermediate frames for Pinyon Shift, targeting Intel NPUs. |
| [SplitFrame Studio / Mirage](https://github.com/SSTGxf/SplitFrame-) | Tests whether a second GPU can generate extra frames and measures how many reach the display. |
| [AMD-Overhaul-Azimuth](https://github.com/SSTGxf/AMD-Overhaul-Azimuth-) | Tests Direct3D 12 optimizations for Forza Horizon 2 on Azimuth with AMD RDNA GPUs. |
| [Vodka Legacy](https://github.com/SSTGxf/vodka-legacy-i7-4790-) | Adapts Vodka for older Direct3D 12 GPUs that lack mesh shaders or hardware ray tracing. |
| [ScarlettCompat](https://github.com/SSTGxf/ScarlettCompat) | Explores running Xbox Series X Game Core titles on Windows. |
| [SplatLauncher](https://github.com/SSTGxf/SplatLauncher) | Organizes Splatoon 2 and 3 libraries, manages profiles and backs up saves. |

## Computational biology & GPU research

| Project | Focus |
| --- | --- |
| [BioLLM](https://github.com/SSTGxf/BioLLM) | Trains Sinclair to answer biology questions and Yamanaka to study protein sequences. |
| [BioCompute-RDNA](https://github.com/SSTGxf/BioCompute-RDNA) | Uses Vulkan to train language models and benchmark matrix operations on the RX 5700 XT. |

## Developer & system tools

| Project | Focus |
| --- | --- |
| [ZERO](https://github.com/SSTGxf/Zero) | Profiles Zen 2 CPUs and tests how thread placement affects matrix multiplication on the Ryzen 7 3800X. |
| [Catalyst](https://github.com/SSTGxf/Catalyst) | Builds and benchmarks code revisions to check whether proposed optimizations improve performance. |
| [Architect](https://github.com/SSTGxf/Architect) | Planned tools for managing repositories and software engineering projects. |
| [IOSTaskMan](https://github.com/SSTGxf/IOSTaskMan) | Displays iPhone CPU, memory, battery and thermal data on a Windows PC. |
| [Trinity Network](https://github.com/SSTGxf/Trinity-Network) | Local-tested orchestration and pairing preview; physical multi-PC acceptance remains open. |
| [Project Session](https://github.com/SSTGxf/Project-Session) | C++20 UDP loopback transport and diagnostic prototype; no playable multiplayer claim. |
| [Discord Rich Presence](https://github.com/SSTGxf/Skate-2-Discord-Rich-Presence) | Windows companion with process detection, renderer classification and IPC diagnostics. |

## Portfolio & profile

| Project | Focus |
| --- | --- |
| [SSTGxf.github.io](https://github.com/SSTGxf/SSTGxf.github.io) | Hosts my [engineering portfolio](https://sstgxf.github.io/) with project summaries, hardware and benchmark results. |
| [SSTGxf](https://github.com/SSTGxf/SSTGxf) | Maintains this GitHub profile and the directory of my public projects. |

## Technology

C++20 · AVX2/FMA · Python · HLSL · Swift · CMake · Direct3D 11/12 · Vulkan · Metal · GPU architecture · reverse engineering · console internals · performance profiling

**Hardware testbeds:** AMD Radeon RX 5700 XT (RDNA1), EVGA GeForce GTX 570 (Fermi, 1.28 GB), AMD Ryzen 7 3800X.

Most projects are experimental and in active development. Repository documentation and reproducible test results are the source of truth for current functionality.
