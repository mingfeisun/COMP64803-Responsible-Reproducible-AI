# Fit-to-Device: Compressing Any Model for Any Hardware
**Group Members: Bala, Cezary, George, Mohammed**

## Project Idea
A reusable pipeline that takes any model, a target application and hardware constraints (memory, latency, CPU/GPU), and returns a smaller model optimised to meet them. We will explore standard compression (pruning, quantisation, distillation) alongside weight space methods.

Local models keep data private, cut energy use and remove cloud dependence. Past attempts often failed by being tied to one use case or needing ML expertise; we aim for a general, easy-to-use framework.

**Outputs:** open-source framework, a family of compressed models with benchmarks, a live demo, and a workshop-paper preprint.

## Team Composition and Task Split
We work together across all areas rather than splitting by person:
- Compression methods: pruning, quantisation, distillation
- Objective/loss design and weight space methods
- Pipeline framework, reproducibility and demo
- Benchmarking on target hardware and applications

## Grant Support
| Item | Purpose | Cost |
|---|---|---|
| Google AI Pro, 4 seats | AI coding assistance for rapid prototyping | £100 |
| RunPod GPU compute | Compression search, distillation and evaluation | £900 |
| **Total** | | **£1,000** |

£900 buys roughly 450 H100-hours on RunPod (~£2/hr), enough for teacher data generation, a few distillation/fine-tune runs of an open model (e.g. Qwen 3) and evals across 3 days.
