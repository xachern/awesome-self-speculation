# Awesome Self-Speculation

A small, curated list of milestone papers on **self-speculation** for LLM inference and visual generation: the target model speeds up its own decoding without a separate, independent draft model. Drafts come from its own layers, from heads attached to it, from a compressed version of itself, or from existing text.

**27 papers** · last updated **2026-12-30**

## Contents

- [Surveys](#surveys)
- [Background](#background)
- [Methods](#methods)
  - [Layer Skipping, Early Exit, Sparsity & Compression](#layer-skipping-early-exit-sparsity--compression)
  - [Attached Heads & Multi-Token Prediction](#attached-heads--multi-token-prediction)
  - [Parallel Decoding, N-gram & Retrieval](#parallel-decoding-n-gram--retrieval)
  - [Visual & Video Generation](#visual--video-generation)
- [Industry Tech Reports](#industry-tech-reports)
- [Benchmarks & Evaluation](#benchmarks--evaluation)

## Surveys

| Year | Title | Source |
|---|---|---|
| 2024 | [Unlocking Efficiency in Large Language Model Inference: A Comprehensive Survey of Speculative Decoding](https://arxiv.org/abs/2401.07851) | ACL 2024 Findings |
| 2025 | [Speculative Decoding and Beyond: An In-Depth Survey of Techniques](https://arxiv.org/abs/2502.19732) | arXiv |

## Background

General speculative decoding with a separate draft model, which self-speculation builds on.

| Year | Title | Source |
|---|---|---|
| 2023 | [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192) | ICML 2023 |
| 2023 | [Accelerating Large Language Model Decoding with Speculative Sampling](https://arxiv.org/abs/2302.01318) | arXiv |

## Methods

### Layer Skipping, Early Exit, Sparsity & Compression

The draft is a cheaper version of the target model itself.

| Year | Title | Source |
|---|---|---|
| 2024 | [Draft & Verify: Lossless Large Language Model Acceleration via Self-Speculative Decoding](https://arxiv.org/abs/2309.08168) | ACL 2024 |
| 2024 | [LayerSkip: Enabling Early Exit Inference and Self-Speculative Decoding](https://arxiv.org/abs/2404.16710) | ACL 2024 |
| 2024 | [Kangaroo: Lossless Self-Speculative Decoding via Double Early Exiting](https://arxiv.org/abs/2404.18911) | NeurIPS 2024 |
| 2025 | [SWIFT: On-the-Fly Self-Speculative Decoding for LLM Inference Acceleration](https://arxiv.org/abs/2410.06916) | ICLR 2025 |
| 2025 | [QuantSpec: Self-Speculative Decoding with Hierarchical Quantized KV Cache](https://arxiv.org/abs/2502.10424) | ICML 2025 |
| 2026 | [Accelerating Large-Scale Reasoning Model Inference with Sparse Self-Speculative Decoding](https://arxiv.org/abs/2512.01278) | MLSys 2026 |

### Attached Heads & Multi-Token Prediction

Lightweight heads or layers on top of the target model's features produce the draft.

| Year | Title | Source |
|---|---|---|
| 2018 | [Blockwise Parallel Decoding for Deep Autoregressive Models](https://arxiv.org/abs/1811.03115) | NeurIPS 2018 |
| 2024 | [Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads](https://arxiv.org/abs/2401.10774) | ICML 2024 |
| 2024 | [EAGLE: Speculative Sampling Requires Rethinking Feature Uncertainty](https://arxiv.org/abs/2401.15077) | ICML 2024 |
| 2024 | [Better & Faster Large Language Models via Multi-token Prediction](https://arxiv.org/abs/2404.19737) | ICML 2024 |
| 2024 | [EAGLE-2: Faster Inference of Language Models with Dynamic Draft Trees](https://arxiv.org/abs/2406.16858) | EMNLP 2024 |
| 2025 | [EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test](https://arxiv.org/abs/2503.01840) | NeurIPS 2025 |

### Parallel Decoding, N-gram & Retrieval

No draft network: tokens come from parallel iteration or from matching existing text.

| Year | Title | Source |
|---|---|---|
| 2023 | [Accelerating Transformer Inference for Translation via Parallel Decoding](https://arxiv.org/abs/2305.10427) | ACL 2023 |
| 2024 | [REST: Retrieval-Based Speculative Decoding](https://arxiv.org/abs/2311.08252) | NAACL 2024 |
| 2024 | [Break the Sequential Dependency of LLM Inference Using Lookahead Decoding](https://arxiv.org/abs/2402.02057) | ICML 2024 |
| 2025 | [SuffixDecoding: Extreme Speculative Decoding for Emerging AI Applications](https://arxiv.org/abs/2411.04975) | NeurIPS 2025 |

### Visual & Video Generation

Drafts are predicted features, velocities or clean estimates from the model's own denoising process. Verification is usually approximate, not lossless.

| Year | Title | Source |
|---|---|---|
| 2025 | [SpeCa: Accelerating Diffusion Transformers with Speculative Feature Caching](https://arxiv.org/abs/2509.11628) | ACM MM 2025 |
| 2026 | [FlowCast: Trajectory Forecasting for Scalable Zero-Cost Speculative Flow Matching](https://arxiv.org/abs/2602.01329) | ICLR 2026 |
| 2026 | [Speculative Forcing for Efficient Autoregressive Video Generation](https://arxiv.org/abs/2610.22347) | arXiv |

## Industry Tech Reports

Model reports whose multi-token prediction (MTP) layers support speculative decoding.

| Year | Title | Source |
|---|---|---|
| 2024 | [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437) | arXiv |
| 2025 | [GLM-4.5: Agentic, Reasoning, and Coding (ARC) Foundation Models](https://arxiv.org/abs/2508.06471) | arXiv |

## Benchmarks & Evaluation

Spec-Bench, an earlier benchmark, was introduced in the first survey above.

| Year | Title | Source |
|---|---|---|
| 2026 | [Speculative Decoding: Performance or Illusion?](https://arxiv.org/abs/2601.11580) | MLSys 2026 |
| 2026 | [SPEED-Bench: A Unified and Diverse Benchmark for Speculative Decoding](https://arxiv.org/abs/2604.09557) | ICML 2026 |
