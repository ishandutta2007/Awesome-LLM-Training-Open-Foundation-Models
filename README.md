<p align="center">
  <img src="assets/banner.svg" alt="Awesome LLM Training & Open Foundation Models Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-LLM-Training-Open-Foundation-Models

## 🌟 Top LLM Training & Open Foundation Models Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Pre-Training From Scratch, Distributed GPU Training, LoRA/QLoRA Fine-Tuning, RLHF/GRPO Alignment & Open-Weight Foundation Models*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM Training & Open Foundation Models**. These platforms and frameworks enable researchers and AI engineers to pre-train foundation models from scratch, run multi-node FSDP/DeepSpeed/Megatron distributed training, execute parameter-efficient LoRA/QLoRA fine-tuning, align models with DPO/GRPO/RLHF, and deploy open-weight architectures.



**Examples** include Hugging Face, Together AI, Fireworks AI, Anyscale, Modal, Replicate, Weights & Biases, MosaicML (Databricks), Predibase, Lamini, and `jingyaogong/minimind` (the category leaders and standout open projects). 



**Open-source emphasis**: This section is heavily expanded with every major active project for pre-training from scratch (MiniMind, LitGPT, llm.c, NanoGPT, Torchtitan, Megatron-LM, DeepSpeed), high-speed fine-tuning & post-training alignment (Unsloth, Axolotl, LLaMA-Factory, Hugging Face TRL, OpenRLHF, veRL), and leading open-weight foundation model families (Llama, Qwen, DeepSeek, Mistral, Gemma, OLMo) — ideal for AI researchers, ML engineers, and developers building custom foundation models.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global AI & LLM training infrastructure and foundation model tooling market is estimated at **$40B–$65B+ annually** (spanning cloud GPU compute, managed fine-tuning/inference APIs, and MLOps platforms) and is growing rapidly as enterprises shift toward custom post-training and open-weight models. The sector is **moderately concentrated at the hyperscaler/compute layer** (dominated by NVIDIA, Databricks, and major AI clouds) while remaining **highly fragmented at the developer tooling, fine-tuning, and alignment layer**, where specialized SaaS platforms and open-source frameworks compete on speed, cost efficiency, and ecosystem lock-in.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| --- | --- | --- | --- | --- |
| **[MosaicML (Databricks AI Model Training)](https://databricks.com)** | Enterprise foundation model training platform enabling organizations to pre-train and fine-tune custom LLMs on proprietary data with Unity Catalog governance. | From $0.07/DBU (plus cloud VM costs) | 14-day free trial (cloud VM costs apply); Community Edition free forever with micro-clusters | ~$230B+ valuation (Databricks; $7B–$8B ARR; MosaicML acquired for $1.3B) |
| **[Fireworks AI](https://fireworks.ai)** | Fast generative AI platform providing supervised fine-tuning, reinforcement fine-tuning, and low-latency FireAttention deployment for open models. | From $0.05 / 1M input tokens (serverless); ~$0.50 / 1M tokens (LoRA SFT) | No permanent free tier; limited introductory trial credits on signup before prepaid/pay-as-you-go billing | ~$17.5B–$32B valuation ($1B+ ARR) |
| **[Modal](https://modal.com)** | Serverless cloud compute platform allowing Python engineers to spin up multi-GPU (H100/B200) fine-tuning jobs, Axolotl/Unsloth runs, and training pipelines in seconds. | Starter at $0/mo + compute; Team from $250/mo ($100/mo credits included) | Free forever Starter plan: $30/mo compute credits, 3 seats, 250 containers, 10 concurrent GPUs | ~$15.75B valuation ($1B ARR) |
| **[Hugging Face (AutoTrain & Hub)](https://huggingface.co)** | Collaborative AI platform hosting open-weight foundation models, datasets, and managed AutoTrain / Inference Endpoints for no-code and code-first fine-tuning. | Pro from $9/mo; Team from $20/user/mo | Free forever Hub plan: unlimited public models/datasets/Spaces, standard rate limits & community ZeroGPU queue | ~$4.5B–$12.9B valuation (~$150M ARR) |
| **[Together AI](https://together.ai)** | Dedicated AI cloud offering distributed pre-training, full fine-tuning, LoRA adaptation, and high-throughput inference for open-weight foundation models. | Fine-tuning from ~$0.48 / 1M tokens ($4.00 min/job); H100 from ~$3.99/hr | No permanent free tier; startup credit program ($15K–$50K+ credits) & limited signup trial balance | ~$8.3B valuation ($1B+ ARR) |
| **[Weights & Biases (W&B Training & Weave)](https://wandb.ai)** | MLOps experiment tracking, hyperparameter sweep, and model registry platform engineered for monitoring multi-node LLM loss curves, GPU utilization, and checkpoints. | Pro from $60/mo (up to 10 seats, 100 GB storage) | Free forever Personal/Academic plan: up to 5 seats, 5 GB/mo storage, 1 GB/mo Weave ingestion (<50 employees) | ~$1.7B acquisition by CoreWeave ($1.25B prior VC valuation) |
| **[Anyscale](https://anyscale.com)** | Managed Ray platform built by the creators of Ray for scaling distributed LLM pre-training, post-training RL, and batch inference across multi-node GPU clusters. | From ~$0.0135/hr (CPU) & ~$0.5682/hr (T4 GPU) | $100 in starting trial credits for new users (up to $20,000 via startup grants) | ~$1.65B acquisition by Nscale (~$100M ARR) |
| **[Replicate](https://replicate.com)** | Cloud API platform enabling developers to fine-tune and deploy open-source language, vision, and audio models via Cog containers with pay-per-second billing. | From $0.000025/sec (CPU) & $0.000225/sec (T4 GPU) | No permanent free tier; limited free test runs on select public models before requiring a credit card | Acquired by Cloudflare (private standalone ARR/valuation) |
| **[Predibase](https://predibase.com)** | Managed fine-tuning and serving platform built on Ludwig and LoRAX allowing teams to train and serve hundreds of task-specific LoRA adapters on shared GPUs. | Token-based serverless & GPU-hour clusters (AWS Marketplace / custom enterprise quote) | 14-day (2-week) free trial with trial GPU credits for LoRA fine-tuning & serving | ~$100M–$250M valuation (acquired by Rubrik; ~$4.3M est. ARR) |
| **[Lamini](https://lamini.ai)** | Enterprise LLM platform specializing in memory-tuning and domain-specific model customization for high-accuracy factual recall on private data. | Lamini Pro from $99/mo (hosted inference & core tools) | $300 in free developer trial credits for APIs, memory tuning, and evaluation | ~$100M–$250M valuation (~$770K est. ARR) |



## Open-Source GitHub Projects



- **[MiniMind (`jingyaogong/minimind`)](https://github.com)**  

  Ultra-lightweight open-source project demonstrating how to train a complete 26M–100M parameter LLM from scratch (pre-training, SFT, DPO, RLHF, MoE) in ~2 hours on a single consumer GPU.



- **[Unsloth (`unslothai/unsloth`)](https://github.com)**  

  Apache-2.0 fine-tuning and reinforcement learning framework writing custom Triton kernels to accelerate Llama, Qwen, DeepSeek, and Gemma training 2x faster with 70% less VRAM.



- **[LLaMA-Factory (`hiyouga/LLaMA-Factory`)](https://github.com)**  

  Apache-2.0 unified fine-tuning platform with a zero-code WebUI (`LlamaBoard`) supporting 100+ LLMs/VLMs, LoRA, QLoRA, DoRA, DPO, KTO, ORPO, and PPO.



- **[Axolotl (`axolotl-ai-cloud/axolotl`)](https://github.com)**  

  Apache-2.0 YAML-driven post-training framework streamlining full fine-tuning, QLoRA, sequence packing, FlashAttention-2/3, DeepSpeed, and FSDP across multi-GPU setups.



- **[Hugging Face TRL (`huggingface/trl`)](https://github.com)**  

  Official Apache-2.0 Transformer Reinforcement Learning library providing `SFTTrainer`, `DPOTrainer`, `GRPOTrainer`, `PPOTrainer`, and reward modeling on top of `transformers` and `peft`.



- **[LitGPT (`Lightning-AI/litgpt`)](https://github.com)**  

  Apache-2.0 hackable, clean PyTorch implementations of 20+ open-weight LLMs with flash-attention recipes for pre-training, LoRA/QLoRA fine-tuning, and evaluation.



- **[PyTorch Torchtitan (`pytorch/torchtitan`)](https://github.com)**  

  Official PyTorch native distributed pre-training library implementing 3D/4D parallelism (FSDP2, Tensor Parallel, Pipeline Parallel, Context Parallel) for frontier-scale LLMs.



- **[NVIDIA Megatron-LM (`NVIDIA/Megatron-LM`)](https://github.com)**  

  Research-oriented GPU training framework engineered for massive multi-thousand-GPU transformer pre-training with FP8, Tensor, Pipeline, and Expert Parallelism.



- **[Microsoft DeepSpeed (`microsoft/DeepSpeed`)](https://github.com)**  

  MIT-licensed deep learning optimization library introducing ZeRO-1/2/3 memory partitioning, CPU/NVMe offloading, and scalable distributed LLM training.



- **[veRL - Volcano Engine Reinforcement Learning (`volcengine/verl`)](https://github.com)**  

  Apache-2.0 production-grade RLHF and reasoning post-training framework implementing HybridFlow, PPO, and GRPO with vLLM/SGLang rollout acceleration.



- **[OpenRLHF (`OpenRLHF/OpenRLHF`)](https://github.com)**  

  Apache-2.0 high-performance RLHF framework built on Ray, vLLM, and DeepSpeed scaling PPO, GRPO, DPO, and Kahneman-Tversky Optimization to 70B+ parameter models.



- **[llm.c (`karpathy/llm.c`)](https://github.com)**  

  Andrej Karpathy's minimalist, dependency-free pure C/CUDA implementation for pre-training GPT-2 and Llama-style language models directly on bare metal without PyTorch overhead.



- **[nanoGPT (`karpathy/nanoGPT`)](https://github.com)**  

  Simplest, cleanest ~600-line PyTorch repository for training and fine-tuning medium-sized GPT transformers from scratch for education and rapid experimentation.



- **[AI2 OLMo (`allenai/OLMo`)](https://github.com)**  

  Fully open foundation model family by the Allen Institute for AI releasing Apache-2.0 weights, pre-training code, Dolma datasets, evaluation suites, and intermediate checkpoints.



- **[DeepSeek Open Models (`deepseek-ai`)](https://github.com)**  

  Open-weight Mixture-of-Experts (MoE) and reasoning foundation models (`DeepSeek-V3`, `DeepSeek-R1`) pioneering Multi-Head Latent Attention (MLA) and GRPO reinforcement learning.



- **[Qwen (`QwenLM/Qwen2.5` & `Qwen3`)](https://github.com)**  

  Alibaba's comprehensive open-weight foundation model family spanning dense and MoE language, coding, math, and vision-language models from 0.5B to 235B+ parameters.



- **[Meta Llama & TorchTune (`pytorch/torchtune`)](https://github.com)**  

  Native PyTorch library for easily authoring, fine-tuning, and experimenting with open-weight Llama, Qwen, Gemma, and Mistral models using composable YAML recipes.



### Additional Strong Open-Source Options



- **[Hugging Face PEFT (`huggingface/peft`)](https://github.com)** for Parameter-Efficient Fine-Tuning adapters including LoRA, QLoRA, DoRA, AdaLoRA, and Prefix Tuning.

- **[Mistral AI Open Models (`mistralai/mistral-inference`)](https://github.com)** and **[Google Gemma (`google-deepmind/gemma`)](https://github.com)** for high-efficiency Apache-2.0 and permissive open-weight foundation models.

- **[EleutherAI lm-evaluation-harness (`EleutherAI/lm-evaluation-harness`)](https://github.com)** for the industry-standard benchmark suite evaluating foundation models across 60+ academic and reasoning tasks.

- **[DataTrove (`huggingface/datatrove`)](https://github.com)** and **[NeMo Curator (`NVIDIA/NeMo-Curator`)](https://github.com)** for petabyte-scale pre-training dataset deduplication, filtering, and quality curation.

- **[MergeKit (`arcee-ai/mergekit`)](https://github.com)** for merging pre-trained and fine-tuned open-weight foundation models using SLERP, TIES, DARE, and Frankenmerge recipes.



**Frameworks for building custom systems**: Combine **MiniMind / Torchtitan / LitGPT** (for pre-training from scratch) with **Unsloth / Axolotl / LLaMA-Factory** (for LoRA/QLoRA fine-tuning), **veRL / Hugging Face TRL** (for GRPO/DPO reasoning alignment), **DataTrove** (for dataset curation), and **lm-evaluation-harness** for a complete, open-source LLM training pipeline.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).
