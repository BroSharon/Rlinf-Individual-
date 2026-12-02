# CISPO for RLinf

CISPO adds a token-level policy loss to RLinf’s math reasoning trainer. The example trains DeepSeek-R1-Distill-Qwen-1.5B with GRPO advantages, an FSDP actor, and vLLM rollout.

Installation, CPU tests, and GPU training commands are available in [English](algorithms/cispo/README.md) and [简体中文](algorithms/cispo/README.zh-CN.md).

On a single NVIDIA A40, eight rollout batches completed 32 Adam updates. The first attention layer’s query projection changed by 0.01803 in L2 norm. All 28 logged policy losses were finite. [Training metrics and checkpoint verification](verification/a40-training.json)
