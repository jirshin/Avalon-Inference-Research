# Avalon-# Avalon Inference Engine
## AMD GPU Optimization — Technical Research Report

**Independent Researcher:** jirshin  
**Date:** November 28, 2026  
**Status:** Experimental research and performance validation

### 1. Research Overview

Avalon is an experimental heterogeneous CPU/GPU inference research project based on the upstream Avalon and ggml inference infrastructure.

The research aims to improve quantized large language model inference on AMD GPU architectures, particularly legacy GCN5 hardware, through architecture-aware compute kernels, memory optimization, and efficient backend scheduling.

### 2. Hardware and Experimental Environment

- Intel iMac Pro
- AMD Radeon Pro Vega 56 — 8 GB HBM2
- Intel Xeon W-2140B — 8 cores, 16 threads
- macOS Metal compute backend
- Meta-Llama-3.1-8B-Instruct Q4_K_M

### 3. GPU Architecture Optimization

The research includes:

- Native Wave64 compute kernels.
- Quantized Q4_K and Q6_K matrix multiplication.
- Tiled GEMM for prompt processing.
- Vectorized MatVec kernels for autoregressive decoding.
- Private GPU memory placement.
- F16 attention, RMS normalization, and softmax acceleration.
- Experimental AMD-compatible Flash Attention.

### 4. Measured Performance

| Benchmark | Original Reference | Full Wave64 | MatVec V2 Candidate |
|---|---:|---:|---:|
| Prompt Processing (PP128) | 25.00 | 132.07 | 160.37 |
| Token Generation (TG64) | 4.10 | 22.05 | 40.26 |

All measurements are in tokens per second.

The Full Wave64 results were obtained from three interleaved benchmark repetitions. The MatVec V2 results were obtained from a separate single-run candidate experiment.

In the dedicated MatVec experiment:

- Token generation improved by 82.1% against its corresponding frozen reference.
- Long-context decoding improved from 19.47 to 32.74 tokens/s.
- Numerical validation recorded zero NaN or infinite values.
- Top-1 prediction consistency was 192/192.
- Relative L2 error was approximately 0.00066.

The Full Wave64 implementation passed 28/28 targeted numerical checks.

### 5. Complementary CPU Research

Separate CPU-only AVX-512 optimization experiments achieved the following three-run median results:

| Benchmark | Throughput |
|---|---:|
| PP128, 16 threads | 69.76 tokens/s |
| PP512, 16 threads | 74.94 tokens/s |
| TG64, 8 threads | 11.20 tokens/s |

Independent repeat measurements confirmed similar results.

### 6. Planned Research

Additional AMD Token Lab points would support:

- AI-assisted GPU kernel research and code review.
- Quantized inference optimization and benchmark analysis.
- Long-context inference and attention research.
- Autonomous AI agent reasoning and tool-calling evaluation.
- Numerical correctness and reliability testing.
- Portability research for additional AMD GPU architectures.
- Publication of reproducible benchmark methodologies and research findings.

GPU cloud hours, if separately available, would support accelerator-based experiments and cross-architecture validation.

### 7. Research Evidence

The reported results were verified against local benchmark and validation documents:

- AVALON_NATIVE_PORT_REPORT.md
- AVALON_MATVEC_VALIDATION.json
- AVALON_MATVEC_BENCHMARK.csv
- AVALON_CPU_FINAL_REPORT.md
- AVALON_CPU_FINAL_BENCHMARK.csv

### 8. Related Upstream Projects

- https://github.com/freriadoc/Avalon
- https://github.com/ggml-org/llama.cpp
- https://github.com/engeldlgado/toshllm
- https://github.com/ROCm/ROCm

### 9. Research Limitations

The results represent independent local experiments and are not AMD-certified benchmarks. The MatVec candidate requires additional repeated measurements and sustained stability testing. Generalization to other GPU architectures remains future work.

This report documents independent optimization research based on upstream projects. It does not claim ownership of their original implementations.

The full research source code is not included in this public documentation.-Research
