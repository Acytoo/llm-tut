# LLM Tutorials

Jupyter notebooks for the LLM tutorial series, grouped by blog post (available in [English](https://acytoo.com/en/ladder/llm-tut-0-intro/) and [中文](https://acytoo.com/ladder/llm-tut-0-intro/)). Pretrained checkpoints, tokenizers, and adapters are hosted on Hugging Face at [`acytoo/llm-tut`](https://huggingface.co/acytoo/llm-tut).

## English

[Series Preface and Table of Contents](https://acytoo.com/en/ladder/llm-tut-0-intro/)

*(Code, comments, plots, and logs in all notebooks are in English. Parts 5 to 12 and 15 train on Chinese corpora so every experiment matches the shared checkpoints on Hugging Face; Part 4 also includes an English-corpus edition under `en/`.)*

### 1. From Bigram to GPT-2

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-1-gpt2/)

- [Bigram model](llm_tut1_bigram.ipynb)
- [MLP model](llm_tut2_mlp.ipynb)
- [Simple Transformer language model](llm_tut3_simplellm.ipynb)

### 2. Music Generation

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-2-musicgen/)

- [Piano music generation](llm_tut3_1_simplellm_musicgen.ipynb)

### 3. nanoGPT and Multimodal Training

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-3-nano-gpt-multimodal/)

- [nanoGPT with pretrained GPT-2 weights](llm_tut3_2_nano_gpt2.ipynb)
- [Chinese, English, and music](llm_tut3_3_nano_gpt_multimodal.ipynb)

### 4. Tokenization and Position Embeddings

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-4-tokenizer-position-embedding/)

- [Character-level baseline](en/llm_tut4_0_nano_gpt_base_en.ipynb)
- [BPE tokenizer](en/llm_tut4_1_nano_gpt_bpe_en.ipynb)
- [BPE and RoPE](en/llm_tut4_2_nano_gpt_bpe_rope_en.ipynb)

### 5. RMSNorm, SwiGLU, and KV Cache

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-5-rmsnorm-swiglu-kv-cache/)

- [RMSNorm](llm_tut5_1_nano_gpt_rmsnorm.ipynb)
- [SwiGLU](llm_tut5_2_nano_gpt_swiglu.ipynb)
- [KV Cache](llm_tut5_3_nano_gpt_kv_cache.ipynb)

### 6. Scaling, GQA, and Mixture of Experts

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-6-gqa-moe/)

- [Initial L4 experiment](llm_tut6_0_nano_gpt_new_base.ipynb)
- [MHA baseline](llm_tut6_1_nano_gpt_base.ipynb)
- [Grouped-query attention](llm_tut6_2_nano_gpt_gqa.ipynb)
- [GQA and sparse MoE](llm_tut6_3_nano_gpt_moe.ipynb)

### 7. SFT and LoRA

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-7-sft-lora/)

- [Initial SFT experiment (6.3 base)](llm_tut7_0_nano_gpt_moe_sft.ipynb)
- [Full-parameter SFT](llm_tut7_1_nano_gpt_moe_sft.ipynb)
- [Attention-only and attention + MoE LoRA](llm_tut7_2_nano_gpt_moe_lora.ipynb)

### 8. Preference Alignment and DPO

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-8-dpo/)

- [DPO and NLL-anchored RPO on Sparse MoE](llm_tut8_nano_gpt_moe_dpo.ipynb)

### 9. RLVR and GRPO

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-9-grpo/)

- [Online verifiable-reward RL and GRPO](llm_tut9_nano_gpt_moe_grpo.ipynb)

### 10. From Fitting to Understanding?

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-10-understanding-and-agi/)

*(Conceptual overview and experimental roadmap; no notebook.)*

### 11. Semantic Representations and MoE Dissection

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-11-moe-semantics-probe/)

- [Counterfactual QA, MoE token routing, and residual-stream probes](llm_tut11_moe_semantics_probe.ipynb)

### 12. Looped Transformers and Hybrid KV Cache

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-12-loop-transformer/)

- [Looped MoE continued pretraining, SFT/GRPO, and hybrid KV Cache](llm_tut12_loop_transformer.ipynb)

### 13. Othello-GPT and Manhattan Street Navigation

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-13-othello-gpt-navigation/)

- [Othello-GPT linear probes/causal interventions and Manhattan detour navigation](llm_tut13_othello_gpt_navigation.ipynb)

### 14. Orbit Prediction and Gravity Probes

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-14-orbital-mechanics-world-model/)

- [3-body symplectic trajectories, few-shot force probes, and OOD radius extrapolation](llm_tut14_orbital_mechanics_world_model.ipynb)

### 15. Modern MoE: Fine-Grained Experts, Shared Experts, Aux-Loss-Free Routing, and Grouped GEMM

[Read the blog post](https://acytoo.com/en/ladder/llm-tut-15-modern-moe/)

- [Progressive 4-arm ablation (15.1-15.4), Aux-Loss-Free Sigmoid dynamic bias, shared-expert diagnostics, and Zero-Sync Grouped GEMM benchmarks](llm_tut15_modern_moe.ipynb)

---

## Chinese (中文)

[系列前言与目录](https://acytoo.com/ladder/llm-tut-0-intro/)

### 1. From Bigram to GPT-2

[Read the blog post](https://acytoo.com/ladder/llm-tut-1-gpt2/)

- [Bigram model](llm_tut1_bigram.ipynb)
- [MLP model](llm_tut2_mlp.ipynb)
- [Simple Transformer language model](llm_tut3_simplellm.ipynb)

### 2. Music Generation

[Read the blog post](https://acytoo.com/ladder/llm-tut-2-musicgen/)

- [Piano music generation](llm_tut3_1_simplellm_musicgen.ipynb)

### 3. nanoGPT and Multimodal Training

[Read the blog post](https://acytoo.com/ladder/llm-tut-3-nano-gpt-multimodal/)

- [nanoGPT with pretrained GPT-2 weights](llm_tut3_2_nano_gpt2.ipynb)
- [Chinese, English, and music](llm_tut3_3_nano_gpt_multimodal.ipynb)

### 4. Tokenization and Position Embeddings

[Read the blog post](https://acytoo.com/ladder/llm-tut-4-tokenizer-position-embedding/)

- [Character-level baseline](llm_tut4_0_nano_gpt_base.ipynb)
- [BPE tokenizer](llm_tut4_1_nano_gpt_bpe.ipynb)
- [BPE and RoPE](llm_tut4_2_nano_gpt_bpe_rope.ipynb)

### 5. RMSNorm, SwiGLU, and KV Cache

[Read the blog post](https://acytoo.com/ladder/llm-tut-5-rmsnorm-swiglu-kv-cache/)

- [RMSNorm](llm_tut5_1_nano_gpt_rmsnorm.ipynb)
- [SwiGLU](llm_tut5_2_nano_gpt_swiglu.ipynb)
- [KV Cache](llm_tut5_3_nano_gpt_kv_cache.ipynb)

### 6. Scaling, GQA, and Mixture of Experts

[Read the blog post](https://acytoo.com/ladder/llm-tut-6-gqa-moe/)

- [Initial L4 experiment](llm_tut6_0_nano_gpt_new_base.ipynb)
- [MHA baseline](llm_tut6_1_nano_gpt_base.ipynb)
- [Grouped-query attention](llm_tut6_2_nano_gpt_gqa.ipynb)
- [GQA and sparse MoE](llm_tut6_3_nano_gpt_moe.ipynb)

### 7. SFT and LoRA

[Read the blog post](https://acytoo.com/ladder/llm-tut-7-sft-lora/)

- [Initial SFT experiment (6.3 base)](llm_tut7_0_nano_gpt_moe_sft.ipynb)
- [Full-parameter SFT](llm_tut7_1_nano_gpt_moe_sft.ipynb)
- [Attention-only and attention + MoE LoRA](llm_tut7_2_nano_gpt_moe_lora.ipynb)

### 8. Preference Alignment and DPO

[Read the blog post](https://acytoo.com/ladder/llm-tut-8-dpo/)

- [DPO and NLL-anchored RPO on Sparse MoE](llm_tut8_nano_gpt_moe_dpo.ipynb)

### 9. RLVR and GRPO

[Read the blog post](https://acytoo.com/ladder/llm-tut-9-grpo/)

- [Online verifiable-reward RL and GRPO](llm_tut9_nano_gpt_moe_grpo.ipynb)

### 10. From Fitting to Understanding?

[Read the blog post](https://acytoo.com/ladder/llm-tut-10-understanding-and-agi/)

*(Conceptual overview and experimental roadmap; no notebook.)*

### 11. Semantic Representations and MoE Routing Anatomy

[Read the blog post](https://acytoo.com/ladder/llm-tut-11-moe-semantics-probe/)

- [Counterfactual QA, MoE token routing, and residual-stream probes](llm_tut11_moe_semantics_probe.ipynb)

### 12. Looped Transformer and Hybrid KV Cache

[Read the blog post](https://acytoo.com/ladder/llm-tut-12-loop-transformer/)

- [Looped MoE continued pretraining, SFT/GRPO, and hybrid KV Cache](llm_tut12_loop_transformer.ipynb)

### 13. Othello-GPT and Manhattan Street Navigation

[Read the blog post](https://acytoo.com/ladder/llm-tut-13-othello-gpt-navigation/)

- [Othello-GPT linear probes/causal interventions and Manhattan detour navigation](llm_tut13_othello_gpt_navigation.ipynb)

### 14. Orbital Mechanics Prediction and Force Inductive Bias Probes

[Read the blog post](https://acytoo.com/ladder/llm-tut-14-orbital-mechanics-world-model/)

- [3-body symplectic trajectories, few-shot force probes, and OOD radius extrapolation](llm_tut14_orbital_mechanics_world_model.ipynb)

### 15. Modern MoE: Fine-Grained Experts, Shared Experts, Aux-Loss-Free Routing, and Grouped GEMM

[Read the blog post](https://acytoo.com/ladder/llm-tut-15-modern-moe/)

- [Progressive 4-arm ablation (15.1-15.4), Aux-Loss-Free Sigmoid dynamic bias, shared-expert diagnostics, and Zero-Sync Grouped GEMM benchmarks](llm_tut15_modern_moe.ipynb)
