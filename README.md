# AI Infra / GPU Orchestration Reading List

Curated reading list for understanding GPU orchestration, scheduling, and distributed training/serving infrastructure — the domain knowledge behind AI infra roles at places like OpenAI, Anthropic, and Modal.

Read roughly in this order.

## 1. OpenAI — Scaling Kubernetes

- [Scaling Kubernetes to 7,500 nodes](https://openai.com/index/scaling-kubernetes-to-7500-nodes/)
- [Scaling Kubernetes to 2,500 nodes](https://openai.com/index/scaling-kubernetes-to-2500-nodes/) (earlier companion post)

## 2. Meta — GenAI Infrastructure

- [Building Meta's GenAI Infrastructure](https://engineering.fb.com/2024/03/12/data-center-engineering/building-metas-genai-infrastructure/) — two 24,576-H100 clusters, RoCE vs InfiniBand
- [How Meta trains large language models at scale](https://engineering.fb.com/2024/06/12/data-infrastructure/training-large-language-models-at-scale-meta/) (software companion)

## 3. Hugging Face — Ultra-Scale Playbook

- [The Ultra-Scale Playbook: Training LLMs on GPU Clusters](https://huggingface.co/spaces/nanotron/ultrascale-playbook)
- [Static mirror (faster load)](https://nanotron-ultrascale-playbook.static.hf.space/)

## 4. MegaScale (ByteDance, NSDI'24)

- [USENIX presentation](https://www.usenix.org/conference/nsdi24/presentation/jiang-ziheng)
- [arXiv](https://arxiv.org/abs/2402.15627)
- [Reliability follow-up: Robust LLM Training Infrastructure at ByteDance](https://arxiv.org/pdf/2509.16293)

## 5. Cluster Scheduling Canon

- [Survey: Deep Learning Workload Scheduling in GPU Datacenters](https://dl.acm.org/doi/full/10.1145/3638757) (read first — maps the field)
- [Gandiva (OSDI'18)](https://www.usenix.org/system/files/osdi18-xiao.pdf)
- [Pollux (OSDI'21)](https://www.pdl.cmu.edu/PDL-FTP/CloudComputing/osdi21-pollux.pdf)
- [Gavel (OSDI'20)](https://people.eecs.berkeley.edu/~matei/papers/2020/osdi_gavel.pdf) (optional)

## 6. Inference Serving Lineage

Read in order — each paper is explicitly reacting to the previous one.

- [Orca (OSDI'22)](https://www.usenix.org/conference/osdi22/presentation/yu) — continuous batching, 36.9x throughput over FasterTransformer at equal latency
- [PagedAttention / vLLM (SOSP'23)](https://arxiv.org/abs/2309.06180) — 2-4x over FasterTransformer and Orca
- [Sarathi-Serve (OSDI'24)](https://arxiv.org/abs/2403.02310) — chunked prefill, 2.6x serving capacity on Mistral-7B
- [Mooncake (FAST'25)](https://www.usenix.org/conference/fast25/presentation/qin) — Kimi's production system, 59-498% effective capacity gain across thousands of nodes ([arXiv](https://arxiv.org/abs/2407.00079))

## 7. Modal — Engineering Blog

Read before interviewing at Modal specifically — their loop expects candidates to discuss this content as a peer.

- [GPU Memory Snapshots: Supercharging sub-second startup](https://modal.com/blog/gpu-mem-snapshots)
- [Memory snapshots: Checkpoint/restore for sub-second startup](https://modal.com/blog/mem-snapshots)
- [Cold start performance docs](https://modal.com/docs/guide/cold-start)
- [GPU Glossary](https://modal.com/gpu-glossary)
