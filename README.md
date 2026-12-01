# REI GPU — Architecture Research Lab

**Rootcastle Engineering & Innovation** · Research draft R0.1 · 1 December 2026

![Original reference accelerator concept](docs/concept.svg)

REI GPU is an exploratory accelerator architecture study, not a replacement for any commercial GPU. It links a physical product concept to transparent, executable compute, memory, power and thermal assumptions. The goal is to make architectural trade-offs inspectable before committing to RTL, FPGA hardware or physical design.

**Scope:** original concept drawings, analytical performance model, CPU correctness fixtures and a staged experimental roadmap. There is no fabricated silicon, verified PCB, firmware, hardware driver, or measured GPU throughput in this release.

## Reference architecture

![Proposed accelerator architecture](docs/architecture.svg)

The proposed reference profile contains 32 compute clusters of 64 FP32 lanes, eight 32-bit memory channels and eight core power phases. A host command queue, DMA interface, dispatch logic, shared cache, memory controllers, and board-management plane are separate design boundaries. Their protocols and implementation are not yet specified. The visual board envelope is a design assumption, not a manufacturing drawing.

## Analytical design space

| Profile | FP32 peak (TFLOP/s) | Memory peak (GB/s) | Board input (W) | Mean core phase current (A) |
|---|---:|---:|---:|---:|
| Compact | 3.2768 | 256 | 112.22 | 13.89 |
| Reference | 7.3728 | 576 | 215.56 | 20.83 |
| Compute | 12.288 | 768 | 305.56 | 20.37 |

![Analytical roofline trade-space](docs/roofline.svg)

All numbers are model outputs using the assumptions in `results/assumptions.json`, not device specifications or benchmark results. Peak FP32 assumes one FMA per lane per cycle (two FLOPs); actual occupancy and scheduling are unknown. Memory bandwidth is the raw signaling ceiling. Board power uses a common assumed conversion efficiency; phase current is an ideal average, not a component rating. The temperature proxy excludes package, hotspot and cooler details and must not be used for thermal qualification.

## Reproduce

Python 3.10+ and a C++17 compiler; Python model and SVG chart require only the standard library.

```sh
python3 rei_gpu.py
python3 render_roofline.py
python3 -m unittest -v
c++ -std=c++17 -Wall -Wextra -Werror -O2 src/reference.cpp -o /tmp/rei_gpu_reference
/tmp/rei_gpu_reference
```

The Python model writes three reproducible artifacts to `results/`. The C++ program checks deterministic SAXPY and GEMM CPU fixtures; it intentionally does not report GPU speed or claim device execution. See [validation](docs/validation.md) for the actual scope of checks, and [research roadmap](docs/research.md) for the proposed next experiments.

## Research references and future adapters

| Project | Research use | Status |
|---|---|---|
| [Vortex](https://github.com/vortexgpgpu/vortex) | RISC-V GPGPU simulator, RTL and FPGA research | Reference only |
| [OpenGPU](https://github.com/OpenGPGPU/opengpu) | SIMT graphics and Linux driver architecture | Reference only |
| [MIAOW](https://github.com/VerticalResearchGroup/miaow) | Alternative open GPU microarchitecture | Reference only |
| [Accel-Sim](https://github.com/accel-sim/accel-sim-framework) | Trace-driven performance correlation | Reference only |
| [CCCL](https://github.com/NVIDIA/cccl) | CUDA C++ parallel primitives, comparator on supported hardware | Reference only |
| [OpenCL-Wrapper](https://github.com/ProjectPhysX/OpenCL-Wrapper) | Portable C++ OpenCL experiment adapter | Reference only |
| [Kompute](https://github.com/KomputeProject/kompute) | Vulkan compute experiment adapter | Reference only |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Application workload and multi-backend reference | Reference only |

Discovery source: [GitHub GPU acceleration / C++](https://github.com/topics/gpu-acceleration?l=c%2B%2B). The exact recently-updated sort URL returned HTTP 429 during review; the accessible indexed C++ listing and upstream repositories were used instead. No third-party code or original reference photograph is redistributed. External projects are not integrated, tested, endorsed or affiliated with REI GPU. Each upstream license must be evaluated before reuse.

## Repository structure

- `rei_gpu.py`: parametric analytical model and CSV/JSON export.
- `test_rei_gpu.py`: model invariants and invalid-input tests.
- `render_roofline.py`: reproducible model-derived vector plot.
- `src/reference.cpp`: C++17 CPU correctness fixtures.
- `docs/`: original vector drawings, methods, experiment plan and validation record.
- `results/`: generated assumptions and numerical outputs.
- `CITATION.cff`: citation metadata for this draft; no DOI or peer-review claim.
- `SHA256SUMS`: file-integrity manifest.

## Rights and status

Copyright 2026 Rootcastle Engineering & Innovation. A public research repository does not grant an open-source license; redistribution permissions for this original project have not yet been selected. All external references retain their respective rights. The wordmark in the concept is typographic research labeling, not a new official logo.
