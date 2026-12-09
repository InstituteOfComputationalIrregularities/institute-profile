# PROJECT LAZARUS

**Institute of Computational Irregularities** | Proposed research | 2026-12-09

## Research question
Can software-induced obsolescence be reversed by developing and validating modern computational workloads for abandoned GPU architectures?

## Initial target
Jurassic Park: NVIDIA Quadro K4000, Kepler GK106, 3 GB VRAM, compute capability 3.0. Investigate CUDA 10.2 targeting sm_30, subject to verification of driver, compiler and host compatibility. Evaluate existing compatible backends before writing replacements. No working inference configuration has yet been demonstrated.

## Technical programme
1. Establish CPU reference inference and hardware/toolchain inventory.
2. Implement and test individual kernels: quantised matrix-vector multiplication, RMS normalisation, RoPE, attention, softmax, activations and KV cache operations.
3. Compare outputs against CPU references with documented numerical tolerances and representative inputs.
4. Integrate a minimal inference pipeline for a small quantised open-weight language model, initially targeting approximately 1B parameters subject to actual memory requirements.
5. Benchmark throughput, latency, memory, power and energy per token; record failures and compare against CPU and newer GPU baselines.
6. Publish reproducible source, build instructions, compatibility matrix and limitations.

AI-assisted software development is encouraged, with human review, compilation, tests and numerical validation. Legacy toolchains should be isolated where appropriate. Lack of tensor cores, modern low-precision acceleration and newer CUDA features may limit performance; success is not assumed.

## Circular computational economy
Recover discarded hardware, restore software compatibility, use the restored hardware to perform useful research and potentially assist development of further compatibility software. Measure whether reuse actually delivers environmental and economic benefits rather than assuming it does. Record acquisition and repair costs, energy per useful workload, maintenance burden, and where evidence permits, avoided replacement impacts. Compare continued operation against newer efficient equipment; reuse is not always the lower-impact option.

**Institutional circular research loop:** AI assists development of software for obsolete hardware; restored hardware runs AI; that AI forecasts when AI may render humanity obsolete. The final stage is forecasting only, not autonomous self-modification or deployment.

## Related projects
- NECROMANCER: distinguishes functional obsolescence from inefficiency and supplies cross-generation benchmarks.
- SKYNET: local inference workloads and infrastructure.
- JUDGMENT DAY: downstream forecasting workload for validated inference systems.

**Status:** Concept registered; implementation, compatibility checks and environmental assessment pending.
