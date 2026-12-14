<div align="center">

# Awesome Coding-Agent Data Synthesis

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)

**Executable environments, verifiable tasks, and trajectories for autonomous coding agents.**

</div>

As coding models advance from single-turn code completion to autonomous, long-horizon coding agents, **scalable, executable, and verifiable data** has become a core bottleneck. Developing and evaluating capable coding agents increasingly relies on automated synthesis pipelines that transform diverse information sources into containerized environments, verifiable tasks, and training trajectories.

This repository curates open resources and research on **coding-agent data synthesis** across **SWE**, **Terminal**, **Frontend & Application**, **Cybersecurity**, and **Scientific** domains:

- **[Public Training Datasets](#public-training-datasets)** — Open-source executable task collections, containerized environments, and SFT/RL trajectory corpora with reported scales.
- **[Coding Agent Benchmarks](#coding-agent-benchmarks)** — Mainstream interactive benchmarks across domains and major versions for tracking frontier agent capabilities.
- **[Paper List](#paper-list)** — Research papers on automated task and environment synthesis, organized by construction mechanism and information source.

Community suggestions and pull requests are warmly welcome! 🙌

## Contents

- [Public Training Datasets](#public-training-datasets)
  - [SWE](#swe)
  - [Terminal](#terminal)
  - [Frontend & Application](#frontend--application)
  - [Cybersecurity](#cybersecurity)
  - [Scientific](#scientific)
- [Coding Agent Benchmarks](#coding-agent-benchmarks)
  - [SWE](#swe-1)
  - [Terminal](#terminal-1)
  - [Frontend & Application](#frontend--application-1)
  - [Cybersecurity](#cybersecurity-1)
  - [Scientific](#scientific-1)
- [Paper List](#paper-list)
  - [Reconstruction](#reconstruction)
  - [Fault Injection and Feature Removal](#fault-injection-and-feature-removal)
  - [Design and Instantiation](#design-and-instantiation)
  - [Reference-based Reproduction](#reference-based-reproduction)
  - [Evolution](#evolution)
- [Contributing](#contributing)

## Public Training Datasets

Scales follow paper-reported figures or official release documentation and may differ from currently downloadable subsets. `--` denotes an unreported count (not zero), `†` marks companion trajectory corpora whose task coverage differs from the listed task collection, `‡` marks multi-domain datasets listed under multiple domains, and `Hub` denotes Harbor Hub.

### SWE

| Dataset | Date | # Tasks | # Trajectories | Links |
|---|---|---:|---:|---|
| **Longtail-SWE** | 2026‑11 | 202 | 6,666 | [Paper](https://arxiv.org/abs/2611.10304) · [HF](https://huggingface.co/datasets/nebius/Longtail-SWE-trajectories) |
| **SWE-rebench V2.1** | 2026‑11 | 21,272 | -- | [Paper](https://proceedings.mlr.press/v306/badertdinov26a.html) · [HF](https://huggingface.co/datasets/ibragim-bad/SWE-rebench-V2.1) · [GitHub](https://github.com/SWE-rebench/SWE-rebench-V2/tree/swe-rebench-v2.1) |
| **SWE-at-Scale v1.0** | 2026‑10 | 7,552 | -- | [Paper](https://arxiv.org/abs/2610.21359) · [HF](https://huggingface.co/datasets/SWE-at-Scale/SWE-at-Scale) · [GitHub](https://github.com/cslsolow/SWE-at-scale) |
| **SI2CA-Training-Trajectories** | 2026‑09 | -- | >43,000 | [HF](https://huggingface.co/datasets/Self-Improving-Coding-Agents/SI2CA-Training-Trajectories) · [GitHub](https://github.com/Self-Improving-Coding-Agents/SI2CA) |
| **DeNovoSWE** | 2026‑06 | 4,818 | ≈11,000 | [Paper](https://arxiv.org/abs/2606.10728) · [HF](https://huggingface.co/datasets/AweAI-Team/DeNovoSWE) · [GitHub](https://github.com/AweAI-Team/DeNovoSWE) |
| **Open-SWE-Traces** | 2026‑06 | 20,000 | 207,489 | [Paper](https://arxiv.org/abs/2606.16038) · [HF](https://huggingface.co/datasets/nvidia/Open-SWE-Traces) |
| **OpenThoughts-Agent-v2 ‡** | 2026‑06 | 5,000 | 100,000† | [Paper](https://arxiv.org/abs/2606.24855) · [HF](https://huggingface.co/open-thoughts) · [GitHub](https://github.com/open-thoughts/OpenThoughts-Agent) |
| **SWE-ZERO-12M** | 2026‑05 | 122,000 | ≈12,290,000 | [HF](https://huggingface.co/datasets/AlienKevin/SWE-ZERO-12M-trajectories) |
| **SWE-Hero** | 2026‑04 | -- | ≈34,300 | [Paper](https://arxiv.org/abs/2604.01496) · [HF](https://huggingface.co/datasets/nvidia/SWE-Hero-openhands-trajectories) |
| **SWE-Zero** | 2026‑04 | -- | ≈318,000 | [Paper](https://arxiv.org/abs/2604.01496) · [HF](https://huggingface.co/datasets/nvidia/SWE-Zero-openhands-trajectories) |
| **daVinci-Env (OpenSWE)** | 2026‑03 | 45,320 | ≈13,000 | [Paper](https://arxiv.org/abs/2603.13023) · [HF](https://huggingface.co/datasets/GAIR/OpenSWE) · [GitHub](https://github.com/GAIR-NLP/OpenSWE) |
| **SWE-bench-Live MultiLang** | 2026‑03 | 1,077 | -- | [Paper](https://arxiv.org/abs/2603.05026) · [HF](https://huggingface.co/datasets/SWE-bench-Live/MultiLang) · [GitHub](https://github.com/microsoft/SWE-bench-Live) |
| **SWE-Next** | 2026‑03 | 2,308 | ≈3,700 | [Paper](https://arxiv.org/abs/2603.20691) · [HF](https://huggingface.co/datasets/TIGER-Lab/SWE-Next) · [GitHub](https://github.com/TIGER-AI-Lab/SWE-Next) |
| **Scale-SWE** | 2026‑02 | 100,000 | 71,498 | [Paper](https://arxiv.org/abs/2602.09892) · [HF](https://huggingface.co/datasets/AweAI-Team/Scale-SWE) · [GitHub](https://github.com/AweAI-Team/ScaleSWE) |
| **SWE-rebench V2** | 2026‑02 | 32,079 | -- | [Paper](https://proceedings.mlr.press/v306/badertdinov26a.html) · [HF](https://huggingface.co/datasets/nebius/SWE-rebench-V2) · [GitHub](https://github.com/SWE-rebench/SWE-rebench-V2) |
| **SWE-rebench V2-PRs** | 2026‑02 | >120,000 | -- | [Paper](https://proceedings.mlr.press/v306/badertdinov26a.html) · [HF](https://huggingface.co/datasets/nebius/SWE-rebench-V2-PRs) · [GitHub](https://github.com/SWE-rebench/SWE-rebench-V2) |
| **SERA** | 2026‑01 | -- | >200,000 | [Paper](https://arxiv.org/abs/2601.20789) · [HF](https://huggingface.co/collections/allenai/open-coding-agents) |
| **SWE-Lego** | 2026‑01 | 32,119 | ≈32,000 | [Paper](https://arxiv.org/abs/2601.01426) · [HF](https://huggingface.co/SWE-Lego) · [GitHub](https://github.com/SWE-Lego/SWE-Lego) |
| **SWE-Bench++** | 2025‑12 | 11,133 | -- | [Paper](https://arxiv.org/abs/2512.17419) · [HF](https://huggingface.co/datasets/TuringEnterprises/SWE-Bench-plus-plus) · [GitHub](https://github.com/TuringEnterprises/SWE-Bench-plus-plus) |
| **SWE-Playground** | 2025‑12 | -- | 704 | [Paper](https://arxiv.org/abs/2512.12216) · [HF](https://huggingface.co/datasets/StephenZhu/SWE-Play-trajectories) |
| **SWE-rebench OpenHands Trajectories** | 2025‑12 | -- | 67,074 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/21bec6ace947b1b58967b945c8ac0f10-Paper-Datasets_and_Benchmarks_Track.pdf) · [HF](https://huggingface.co/datasets/nebius/SWE-rebench-openhands-trajectories) |
| **SWE-Swiss** | 2025‑08 | -- | ≈10,000 | [Paper](https://aclanthology.org/2026.findings-acl.790/) · [HF](https://huggingface.co/SWE-Swiss) · [GitHub](https://github.com/zhenyuhe00/SWE-Swiss) |
| **SWE-Dev (Scaling)** | 2025‑06 | -- | ≈20,000 | [Paper](https://aclanthology.org/2025.findings-acl.193/) · [HF](https://huggingface.co/datasets/zai-org/SWE-Dev-train) · [GitHub](https://github.com/THUDM/SWE-Dev) |
| **SWE-Factory (training corpus)** | 2025‑06 | 2,809 | 2,809 | [Paper](https://doi.org/10.1145/3797119) · [HF](https://huggingface.co/datasets/SWE-Factory/SWE-Factory-Gym) · [GitHub](https://github.com/DeepSoftwareAnalytics/swe-factory) |
| **SWE-bench-Live (Python full)** | 2025‑05 | 1,888 | -- | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/d83c4a745789690f82e86d0ef752ae7c-Paper-Datasets_and_Benchmarks_Track.pdf) · [HF](https://huggingface.co/datasets/SWE-bench-Live/SWE-bench-Live) · [GitHub](https://github.com/microsoft/SWE-bench-Live) |
| **SWE-Dev (FDD)** | 2025‑05 | 14,000 | -- | [Paper](https://arxiv.org/abs/2505.16975) · [HF](https://huggingface.co/datasets/Dorothydu/SWE-Dev) · [GitHub](https://github.com/justLittleWhite/SWE-Dev) |
| **SWE-rebench** | 2025‑05 | 21,336 | -- | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/21bec6ace947b1b58967b945c8ac0f10-Paper-Datasets_and_Benchmarks_Track.pdf) · [HF](https://huggingface.co/datasets/nebius/SWE-rebench) · [GitHub](https://github.com/SWE-rebench/SWE-bench-fork) |
| **Multi-SWE-RL** | 2025‑04 | 4,723 | -- | [Paper](https://arxiv.org/abs/2504.02605) · [HF](https://huggingface.co/datasets/ByteDance-Seed/Multi-SWE-RL) · [GitHub](https://github.com/multi-swe-bench/multi-swe-bench) |
| **Multi-SWE-RL-Verified** | 2025‑04 | 2,232 | -- | [HF](https://huggingface.co/datasets/PrimeIntellect/Multi-SWE-RL-Verified) |
| **Nemotron-RL-Agentic-SWE** | 2025‑04 | 33,776 | -- | [HF](https://huggingface.co/datasets/nvidia/Nemotron-RL-Agentic-SWE-Pivot-v1) |
| **R2E-Gym** | 2025‑04 | 8,135 | 3,321 | [Paper](https://openreview.net/forum?id=7evvwwdo3z) · [HF](https://huggingface.co/datasets/R2E-Gym/R2E-Gym-Subset) · [GitHub](https://github.com/R2E-Gym/R2E-Gym) |
| **SWE-smith** | 2025‑04 | 50,137 | 5,016 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/8b86cf5ace600c48fd188efbb8dedec8-Paper-Datasets_and_Benchmarks_Track.pdf) · [HF](https://huggingface.co/datasets/SWE-bench/SWE-smith) · [GitHub](https://github.com/SWE-bench/SWE-smith) |
| **SWE-Synth** | 2025‑04 | 9,459 | 3,018 | [Paper](https://doi.org/10.1145/3744916.3764562) · [HF](https://huggingface.co/datasets/swesynth/SWE-Synth) · [GitHub](https://github.com/FSoft-AI4Code/SWE-Synth) |
| **SWE-Fixer-Train** | 2025‑01 | ≈110,000 | -- | [Paper](https://arxiv.org/abs/2501.05040) · [HF](https://huggingface.co/datasets/internlm/SWE-Fixer-Train-110K) |
| **SWE-bench-Extra** | 2024‑12 | 6,411 | 80,036† | [Blog](https://nebius.com/blog/posts/scaling-data-collection-for-training-swe-agents) · [HF](https://huggingface.co/datasets/nebius/SWE-bench-extra) |
| **SWE-Gym** | 2024‑12 | 2,438 | 491 | [Paper](https://proceedings.mlr.press/v267/pan25g.html) · [HF](https://huggingface.co/datasets/SWE-Gym/SWE-Gym) · [GitHub](https://github.com/SWE-Gym/SWE-Gym) |
| **SWE-Gym-Lite** | 2024‑12 | 230 | -- | [Paper](https://proceedings.mlr.press/v267/pan25g.html) · [HF](https://huggingface.co/datasets/SWE-Gym/SWE-Gym-Lite) · [GitHub](https://github.com/SWE-Gym/SWE-Gym) |
| **CodeActInstruct ‡** | 2024‑02 | -- | ≈7,000 | [Paper](https://arxiv.org/abs/2402.01030) · [HF](https://huggingface.co/datasets/xingyaoww/code-act) |
| **SWE-bench (train)** | 2023‑10 | 19,008 | -- | [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/file/edac78c3e300629acfe6cbe9ca88fb84-Paper-Conference.pdf) · [HF](https://huggingface.co/datasets/SWE-bench/SWE-bench) · [GitHub](https://github.com/SWE-bench/SWE-bench) |

### Terminal

| Dataset | Date | # Tasks | # Trajectories | Links |
|---|---|---:|---:|---|
| **Skill2Env-Lite** | 2026‑11 | 1,508 | -- | [GitHub](https://github.com/NVlabs/Skill2Env) · [Hub](https://hub.harborframework.com/orgs/skill2env/datasets/skill2env-lite/2) |
| **TerminalHorizon** | 2026‑10 | 1,535 | 2,852 | [Paper](https://arxiv.org/abs/2610.13166) · [HF](https://huggingface.co/datasets/shunzou05/TerminalHorizon-Environment) · [Project](https://zs1314.github.io/TerminalHorizon/) |
| **Skill2Env (NVIDIA)** | 2026‑09 | 7,971 | 15,968 | [Paper](https://www.alphaxiv.org/abs/2609.reinforcing-agents-collective-skills) · [GitHub](https://github.com/NVlabs/Skill2Env) · [Hub](https://hub.harborframework.com/orgs/skill2env/datasets/skill2env/2) |
| **CalibForge** | 2026‑08 | 5,431 | -- | [Paper](https://arxiv.org/abs/2608.06352) · [HF](https://huggingface.co/datasets/AweAI-Team/CalibForge) · [GitHub](https://github.com/AweAI-Team/CalibForge) |
| **FACET-Terminal** | 2026‑08 | 6,078 | 1,200 | [Paper](https://arxiv.org/abs/2608.18580) · [HF](https://huggingface.co/datasets/FACET-Terminal/FACET-Terminal-Tasks-6k) · [GitHub](https://github.com/StoKou/FACET-Terminal) |
| **Recursive Task Synthesis** | 2026‑08 | 37,484 | 10,778 | [Paper](https://arxiv.org/abs/2608.05466) · [HF](https://huggingface.co/datasets/Zhongzhi1228/Recursive-Task-Synthesis) |
| **Meta-Task** | 2026‑07 | ≈15,000 | 3,221 | [Paper](https://arxiv.org/abs/2607.27929) · [HF](https://huggingface.co/datasets/saulpzh/Meta-Task-Data) · [GitHub](https://github.com/goodmanpzh/meta-task) |
| **SETA-Env** | 2026‑07 | 4,567 | 1,112 | [Paper](https://arxiv.org/abs/2607.10891) · [HF](https://huggingface.co/datasets/camel-ai/SETA-Env) |
| **OpenThoughts-Agent-v2 ‡** | 2026‑06 | 5,000 | 100,000† | [Paper](https://arxiv.org/abs/2606.24855) · [HF](https://huggingface.co/open-thoughts) · [GitHub](https://github.com/open-thoughts/OpenThoughts-Agent) |
| **TaskTrove** | 2026‑06 | 1,604,128 | -- | [HF](https://huggingface.co/datasets/open-thoughts/TaskTrove) · [GitHub](https://github.com/open-thoughts/OpenThoughts-Agent) |
| **Terminal-Lego** | 2026‑06 | 15,389 | 15,389 | [Paper](https://arxiv.org/abs/2606.03461) · [HF](https://huggingface.co/datasets/Lego-X/Terminal-Lego-15k) · [GitHub](https://github.com/SWE-Lego/terminal-lego) |
| **Tmax-15k** | 2026‑06 | 14,600 | ≈16,500† | [Paper](https://arxiv.org/abs/2606.23321) · [HF](https://huggingface.co/datasets/TMaxxx/tmax-13k-v1.1-harbor) · [GitHub](https://github.com/hamishivi/tmax) |
| **LiteCoder-Terminal** | 2026‑05 | 602 | 11,255† | [Paper](https://arxiv.org/abs/2605.29559) · [HF](https://huggingface.co/datasets/Lite-Coder/LiteCoder-Terminal-RL-preview) · [GitHub](https://github.com/icip-cas/LiteCoder) |
| **CLI-Gym** | 2026‑02 | 1,655 | 291 | [Paper](https://arxiv.org/abs/2602.10999) · [HF](https://huggingface.co/datasets/LiberCoders/CLI-Gym) · [GitHub](https://github.com/LiberCoders/CLI-Gym) |
| **Nemotron-Terminal-Corpus** | 2026‑02 | -- | 366,154 | [Paper](https://arxiv.org/abs/2602.21193) · [HF](https://huggingface.co/datasets/nvidia/Nemotron-Terminal-Corpus) |
| **Nemotron-Terminal Synthetic Tasks** | 2026‑02 | -- | 264,207 | [Paper](https://arxiv.org/abs/2602.21193) · [HF](https://huggingface.co/datasets/nvidia/Nemotron-Terminal-Synthetic-Tasks) |
| **TermiGen** | 2026‑02 | >3,500 | 3,291 | [Paper](https://arxiv.org/abs/2602.07274) · [GitHub](https://github.com/ucsb-mlsec/terminal-bench-env) |
| **TerminalTraj** | 2026‑02 | -- | 50,733 | [Paper](https://proceedings.mlr.press/v306/wu26ad.html) · [HF](https://huggingface.co/datasets/m-a-p/TerminalTraj-5k-instances) · [GitHub](https://github.com/multimodal-art-projection/TerminalTraj) |
| **Endless Terminals** | 2026‑01 | 3,255 | -- | [Paper](https://arxiv.org/abs/2601.16443) · [HF](https://huggingface.co/datasets/obiwan96/endless-terminals) · [GitHub](https://github.com/kanishkg/endless-terminals) |
| **OpenThoughts-Agent v1** | 2025‑12 | ≈700 | ≈15,200† | [Paper](https://www.openthoughts.ai/blog/agent) · [HF](https://huggingface.co/datasets/open-thoughts/OpenThoughts-Agent-v1-RL) · [GitHub](https://github.com/open-thoughts/OpenThoughts-Agent) |
| **CodeActInstruct ‡** | 2024‑02 | -- | ≈7,000 | [Paper](https://arxiv.org/abs/2402.01030) · [HF](https://huggingface.co/datasets/xingyaoww/code-act) |

### Frontend & Application

| Dataset | Date | # Tasks | # Trajectories | Links |
|---|---|---:|---:|---|
| **DesignWorld** | 2026‑11 | 2,000 | 16,140 | [HF‑Tasks](https://huggingface.co/datasets/FineEnvs/designworld-tasks) · [HF‑SFT](https://huggingface.co/datasets/perpetual-research/designworld-sft) |
| **WebGen-Instruct** | 2025‑05 | 6,667 | 600 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/6841eed8bb6a2ec49e49235c8115efee-Abstract-Datasets_and_Benchmarks_Track.html) · [HF](https://huggingface.co/datasets/luzimu/WebGen-Bench_train_data) · [GitHub](https://github.com/mnluzimu/WebGen-Bench) |
| **Web2Code (train)** | 2024‑06 | ≈884,700 | -- | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/cb66be286795d71f89367d596bf78ea7-Paper-Datasets_and_Benchmarks_Track.pdf) · [HF](https://huggingface.co/datasets/MBZUAI/Web2Code) · [GitHub](https://github.com/MBZUAI-LLM/web2code) |
| **WebCode2M (training)** | 2024‑04 | 2,563,905 | -- | [Paper](https://doi.org/10.1145/3696410.3714889) · [HF](https://huggingface.co/datasets/xcodemind/webcode2m) · [GitHub](https://github.com/CGCL-codes/naturalcc/tree/main/examples/webcode2m) |
| **WebSight (v0.2)** | 2024‑03 | 2,000,000 | -- | [HF](https://huggingface.co/datasets/HuggingFaceM4/WebSight) |

### Cybersecurity

| Dataset | Date | # Tasks | # Trajectories | Links |
|---|---|---:|---:|---|
| **CyberAgentTrace** | 2026‑06 | -- | ≈2,260 | [HF](https://huggingface.co/datasets/WhitzardAgent/CyberAgentTrace) |
| **CTF-Dojo** | 2025‑08 | 658 | 486 | [Paper](https://arxiv.org/abs/2508.18370) · [GitHub](https://github.com/amazon-science/CTF-Dojo) |
| **CyberGym (ARVO tasks)** | 2025‑06 | 1,507 | -- | [Paper](https://arxiv.org/abs/2506.02548) · [HF](https://huggingface.co/datasets/sunblaze-ucb/cybergym) · [GitHub](https://github.com/sunblaze-ucb/cybergym) |

### Scientific

| Dataset | Date | # Tasks | # Trajectories | Links |
|---|---|---:|---:|---|
| **AMDKernelVault** | 2026‑09 | 104,423 | -- | [Paper](https://arxiv.org/abs/2609.12471) · [HF](https://huggingface.co/datasets/amd/AIG-Datasets) · [GitHub](https://github.com/AMD-AGI/AMDKernelVault) |
| **SmolDataEnvs (train)** | 2026‑09 | 5,000 | 4,677 | [HF](https://huggingface.co/datasets/FineEnvs/SmolDataEnvs-harbor-train) · [GitHub](https://github.com/adithya-s-k/FineEnvs/tree/main/04-smoldataenvs) |
| **Dr. Kernel** | 2026‑02 | ≈72,000 | ≈8,000† | [Paper](https://arxiv.org/abs/2602.05885) · [HF‑RL](https://huggingface.co/datasets/hkust-nlp/drkernel-rl-data) · [HF‑SFT](https://huggingface.co/datasets/hkust-nlp/drkernel-coldstart-8k) |
| **ConCuR** | 2025‑10 | 4,892 | 4,892 | [Paper](https://arxiv.org/abs/2510.07356) · [HF](https://huggingface.co/datasets/lkongam/ConCuR) |
| **Jupyter-Agent-Dataset** | 2025‑09 | 51,389 | 51,389 | [HF](https://huggingface.co/datasets/jupyter-agent/jupyter-agent-dataset) |
| **KernelBook** | 2025‑05 | 18,162 | -- | [HF](https://huggingface.co/datasets/GPUMODE/KernelBook) |
| **MLE-Dojo (train)** | 2025‑05 | 150 | -- | [Paper](https://arxiv.org/abs/2505.07782) · [GitHub](https://github.com/MLE-Dojo/MLE-Dojo) |
| **SynSQL-2.5M (OmniSQL)** | 2025‑03 | 2,500,000 | -- | [Paper](https://arxiv.org/abs/2503.02240) · [HF](https://huggingface.co/datasets/seeklhy/SynSQL-2.5M) |
| **AI-CUDA-Engineer-Archive** | 2025‑02 | 30,600 | -- | [Paper](https://arxiv.org/abs/2509.14279) · [HF](https://huggingface.co/datasets/SakanaAI/AI-CUDA-Engineer-Archive) |
| **Code-Feedback** | 2024‑02 | -- | ≈68,000 | [Paper](https://arxiv.org/abs/2402.14658) · [HF](https://huggingface.co/datasets/m-a-p/Code-Feedback) |

## Coding Agent Benchmarks

Distinct versions and major splits (e.g., Lite / Verified / Pro / MultiLang) are listed separately where task composition or scope differs.

### SWE

| Benchmark | Date | # Tasks | Links |
|---|---|---:|---|
| **NL2Repo-Pro** | 2026‑11 | 150 | [Paper](https://arxiv.org/abs/2611.38050) · [GitHub](https://github.com/TokenWave-AI/NL2Repo-Pro) · [HF](https://huggingface.co/datasets/Tokenwave-AI/NL2Repo-Pro) |
| **FrontierCode 2.0** | 2026‑10 | 132 | [Site](https://cognition.com/frontiercode) |
| **Vals Code Migration v1.1** | 2026‑10 | 130 | [Site](https://www.vals.ai/benchmarks/code-migration-v1-1) · [GitHub samples](https://github.com/vals-ai/code-migration-public) · [HF samples](https://huggingface.co/datasets/vals-ai/code_migration) |
| **E2E-SWE** | 2026‑09 | 186 | [Paper](https://arxiv.org/abs/2609.38335) · [GitHub](https://github.com/facebookresearch/E2E-SWE) |
| **FrontierSWE v2** | 2026‑09 | 34 | [GitHub](https://github.com/Proximal-Labs/frontier-swe-v2) · [Site](https://www.frontierswe.com) |
| **SWE-Bench Pro Verified** | 2026‑09 | 731 | [Paper](https://arxiv.org/abs/2609.08149) · [GitHub](https://github.com/open-compass/AgentCompass) · [HF](https://huggingface.co/datasets/opencompass/SWEBench-Pro-Verified) |
| **DeepSWE (v1.1)** | 2026‑06 | 113 | [GitHub](https://github.com/datacurve-ai/deep-swe) · [HF](https://huggingface.co/datasets/datacurve/deep-swe) |
| **FrontierCode v1** | 2026‑06 | 100 | [Site](https://cognition.com/frontiercode) |
| **SWE-Marathon** | 2026‑06 | 20 | [Paper](https://arxiv.org/abs/2606.07682) · [GitHub](https://github.com/abundant-ai/swe-marathon) · [HF](https://huggingface.co/datasets/rdesai2/swe-marathon) |
| **ProgramBench** | 2026‑05 | 200 | [Paper](https://arxiv.org/abs/2605.03546) · [GitHub](https://github.com/facebookresearch/programbench) · [HF](https://huggingface.co/datasets/programbench/ProgramBench-Tests) |
| **SWE-Atlas** | 2026‑05 | 284 | [Paper](https://arxiv.org/abs/2605.08366) · [GitHub](https://github.com/scaleapi/SWE-Atlas) |
| **SWE-Atlas-QnA** | 2026‑05 | 124 | [Paper](https://arxiv.org/abs/2605.08366) · [GitHub](https://github.com/scaleapi/SWE-Atlas) · [HF](https://huggingface.co/datasets/ScaleAI/SWE-Atlas-QnA) |
| **FrontierSWE v1** | 2026‑04 | 17 | [GitHub](https://github.com/Proximal-Labs/frontier-swe) · [Site](https://www.frontierswe.com) |
| **BeyondSWE** | 2026‑03 | 500 | [Paper](https://arxiv.org/abs/2603.03194) · [GitHub](https://github.com/AweAI-Team/BeyondSWE) · [HF](https://huggingface.co/datasets/AweAI-Team/BeyondSWE) |
| **SWE-bench-Live MultiLang** | 2026‑03 | 1,077 | [Paper](https://arxiv.org/abs/2603.05026) · [GitHub](https://github.com/microsoft/SWE-bench-Live) · [HF](https://huggingface.co/datasets/SWE-bench-Live/MultiLang) |
| **FeatureBench V1.1** | 2026‑02 | 200 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/25203d1cc8c58381eab578f4fcf9c4f8-Abstract-Conference.html) · [GitHub](https://github.com/LiberCoders/FeatureBench) · [HF](https://huggingface.co/datasets/LiberCoders/FeatureBench) |
| **NL2Repo-Bench** | 2025‑12 | 104 | [Paper](https://proceedings.mlr.press/v306/ding26j.html) · [GitHub](https://github.com/multimodal-art-projection/NL2RepoBench) |
| **SWE-EVO** | 2025‑12 | 48 | [Paper](https://arxiv.org/abs/2512.18470) · [GitHub](https://github.com/SWE-EVO/SWE-EVO) |
| **SWE-Compass** | 2025‑11 | 2,000 | [Paper](https://arxiv.org/abs/2511.05459) · [GitHub](https://github.com/kwaipilot/swe-compass) |
| **SWE-fficiency** | 2025‑11 | 498 | [Paper](https://arxiv.org/abs/2511.06090) · [GitHub](https://github.com/swe-fficiency/swe-fficiency) · [Site](https://swefficiency.com) |
| **SWE-Bench Pro v1 (public)** | 2025‑09 | 731 | [Paper](https://arxiv.org/abs/2509.16941) · [GitHub](https://github.com/scaleapi/SWE-bench_Pro-os) · [HF](https://huggingface.co/datasets/ScaleAI/SWE-bench_Pro) |
| **SWE-Bench Pro v2 (public)** | 2025‑09 | 642 | [Paper](https://arxiv.org/abs/2509.16941) · [GitHub](https://github.com/scaleapi/SWE-bench_Pro-os) · [HF](https://huggingface.co/datasets/ScaleAI/SWE-bench_Pro) |
| **SWE-QA** | 2025‑09 | 576 | [Paper](https://arxiv.org/abs/2509.14635) · [GitHub](https://github.com/peng-weihan/SWE-QA-Bench) |
| **SWE-Perf** | 2025‑07 | 140 | [Paper](https://arxiv.org/abs/2507.12415) · [GitHub](https://github.com/swe-perf/swe-perf) · [HF](https://huggingface.co/datasets/SWE-Perf/SWE-Perf) |
| **SWE-bench Multilingual** | 2025‑05 | 300 | [GitHub](https://github.com/SWE-bench/SWE-bench) · [HF](https://huggingface.co/datasets/SWE-bench/SWE-bench_Multilingual) |
| **SWE-bench-Live (Python full)** | 2025‑05 | 1,888 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/d83c4a745789690f82e86d0ef752ae7c-Paper-Datasets_and_Benchmarks_Track.pdf) · [GitHub](https://github.com/microsoft/SWE-bench-Live) · [HF](https://huggingface.co/datasets/SWE-bench-Live/SWE-bench-Live) |
| **SWE-bench-Live (Python Verified)** | 2025‑05 | 500 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/d83c4a745789690f82e86d0ef752ae7c-Paper-Datasets_and_Benchmarks_Track.pdf) · [GitHub](https://github.com/microsoft/SWE-bench-Live) · [HF](https://huggingface.co/datasets/SWE-bench-Live/SWE-bench-Live) |
| **SWE-rebench (leaderboard)** | 2025‑05 | 860 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/21bec6ace947b1b58967b945c8ac0f10-Paper-Datasets_and_Benchmarks_Track.pdf) · [GitHub](https://github.com/SWE-rebench/SWE-bench-fork) · [HF](https://huggingface.co/datasets/nebius/SWE-rebench-leaderboard) |
| **Multi-SWE-bench** | 2025‑04 | 1,632 | [Paper](https://arxiv.org/abs/2504.02605) · [GitHub](https://github.com/multi-swe-bench/multi-swe-bench) · [HF](https://huggingface.co/datasets/ByteDance-Seed/Multi-SWE-bench) |
| **SWE-PolyBench** | 2025‑04 | 2,110 | [Paper](https://arxiv.org/abs/2504.08703) · [GitHub](https://github.com/amazon-science/SWE-PolyBench) · [HF](https://huggingface.co/datasets/AmazonScience/SWE-PolyBench) |
| **SWE-Lancer (offline public)** | 2025‑02 | 198 | [Paper](https://arxiv.org/abs/2502.12115) · [GitHub](https://github.com/openai/frontier-evals/tree/main/project/swelancer) |
| **Aider Polyglot** | 2024‑12 | 225 | [Blog](https://aider.chat/2024/12/21/o1-polyglot.html) · [GitHub](https://github.com/Aider-AI/polyglot-benchmark) |
| **Commit0** | 2024‑12 | 54 | [Paper](https://arxiv.org/abs/2412.01769) · [GitHub](https://github.com/commit-0/commit0) · [HF](https://huggingface.co/datasets/wentingzhao/commit0_combined) |
| **SWE-bench Multimodal (public dev)** | 2024‑10 | 100 | [Paper](https://arxiv.org/abs/2410.03859) · [GitHub](https://github.com/SWE-bench/SWE-bench) · [HF](https://huggingface.co/datasets/SWE-bench/SWE-bench_Multimodal) |
| **SWE-bench Verified** | 2024‑08 | 500 | [GitHub](https://github.com/SWE-bench/SWE-bench) · [HF](https://huggingface.co/datasets/SWE-bench/SWE-bench_Verified) |
| **SWT-Bench** | 2024‑06 | 1,983 | [Paper](https://arxiv.org/abs/2406.12952) · [GitHub](https://github.com/logic-star-ai/swt-bench) · [HF](https://huggingface.co/collections/eth-sri/swt-bench-666eaaf17bc421bba8f07f50) |
| **SWT-Bench Lite** | 2024‑06 | 276 | [Paper](https://arxiv.org/abs/2406.12952) · [GitHub](https://github.com/logic-star-ai/swt-bench) · [HF](https://huggingface.co/collections/eth-sri/swt-bench-666eaaf17bc421bba8f07f50) |
| **SWE-bench Lite** | 2024‑04 | 300 | [GitHub](https://github.com/SWE-bench/SWE-bench) · [HF](https://huggingface.co/datasets/SWE-bench/SWE-bench_Lite) |
| **SWE-bench (test)** | 2023‑10 | 2,294 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/file/edac78c3e300629acfe6cbe9ca88fb84-Paper-Conference.pdf) · [GitHub](https://github.com/SWE-bench/SWE-bench) · [HF](https://huggingface.co/datasets/SWE-bench/SWE-bench) |

### Terminal

| Benchmark | Date | # Tasks | Links |
|---|---|---:|---|
| **Terminal-Bench 4.1** | 2026‑11 | 66 | [GitHub](https://github.com/harbor-framework/terminal-bench) · [Hub](https://hub.harborframework.com/orgs/terminal-bench/datasets/terminal-bench/5) |
| **Terminal-Bench 4.1 CPU** | 2026‑11 | 63 | [GitHub](https://github.com/harbor-framework/terminal-bench) |
| **Terminal-Bench 4.0** | 2026‑08 | 66 | [GitHub](https://github.com/harbor-framework/terminal-bench) |
| **Terminal-Bench 3.0** | 2026‑07 | 74 | [GitHub](https://github.com/harbor-framework/terminal-bench) |
| **Terminal-Bench 2.1** | 2026‑05 | 89 | [Paper](https://arxiv.org/abs/2601.11868) · [GitHub](https://github.com/harbor-framework/terminal-bench) |
| **TerminalWorld** | 2026‑05 | 1,530 | [Paper](https://arxiv.org/abs/2605.22535) · [GitHub](https://github.com/terminalworld/TerminalWorld) · [HF](https://huggingface.co/datasets/terminalworld/TerminalWorld) |
| **TerminalWorld-Verified** | 2026‑05 | 200 | [Paper](https://arxiv.org/abs/2605.22535) · [GitHub](https://github.com/terminalworld/TerminalWorld) · [HF](https://huggingface.co/datasets/terminalworld/TerminalWorld) |
| **OpenThoughts-TBLite** | 2026‑02 | 100 | [Blog](https://www.openthoughts.ai/blog/openthoughts-tblite) · [GitHub](https://github.com/open-thoughts/OpenThoughts-TBLite) · [HF](https://huggingface.co/datasets/open-thoughts/OpenThoughts-TBLite) |
| **Terminal-Bench Pro (public)** | 2025‑12 | 200 | [Paper](https://arxiv.org/abs/2512.24873) · [GitHub](https://github.com/alibaba/terminal-bench-pro) · [HF](https://huggingface.co/datasets/alibabagroup/terminal-bench-pro) |
| **Terminal-Bench 2.0** | 2025‑11 | 89 | [Paper](https://arxiv.org/abs/2601.11868) · [GitHub](https://github.com/harbor-framework/terminal-bench) |
| **Terminal-Bench 1.0** | 2025‑05 | 80 | [GitHub](https://github.com/harbor-framework/terminal-bench) |
| **InterCode (Bash + SQL)** | 2023‑06 | 1,234 | [Paper](https://arxiv.org/abs/2306.14898) · [GitHub](https://github.com/princeton-nlp/intercode) |

### Frontend & Application

| Benchmark | Date | # Tasks | Links |
|---|---|---:|---|
| **SlopCodeBench** | 2026‑03 | 980 | [Paper](https://arxiv.org/abs/2603.24755) · [GitHub](https://github.com/SprocketLab/slop-code-bench) · [HF](https://huggingface.co/datasets/gabeorlanski/slopcodebench) |
| **Vision2Web** | 2026‑03 | 193 | [Paper](https://proceedings.mlr.press/v306/he26n.html) · [GitHub](https://github.com/zai-org/Vision2Web) · [HF](https://huggingface.co/datasets/zai-org/Vision2Web) |
| **FullStack-Bench** | 2026‑02 | 101 | [Paper](https://proceedings.mlr.press/v306/lu26ab.html) · [GitHub](https://github.com/mnluzimu/FullStack-Bench) · [HF](https://huggingface.co/datasets/luzimu/FullStack-Bench) |
| **RepoGenesis Verified** | 2026‑01 | 30 | [Paper](https://aclanthology.org/2026.acl-long.415/) · [GitHub](https://github.com/microsoft/DKI_LLM/tree/main/RepoGenesis) |
| **ArtifactsBench** | 2025‑07 | 1,825 | [Paper](https://arxiv.org/abs/2507.04952) · [GitHub](https://github.com/Tencent-Hunyuan/ArtifactsBenchmark) · [HF](https://huggingface.co/datasets/tencent/ArtifactsBenchmark) |
| **DesignBench** | 2025‑06 | 1,043 | [Paper](https://arxiv.org/abs/2506.06251) · [GitHub](https://github.com/WebPAI/DesignBench) · [HF](https://huggingface.co/datasets/whale99/DesignBench) |
| **FrontendBench** | 2025‑06 | 148 | [Paper](https://arxiv.org/abs/2506.13832) |
| **Web-Bench** | 2025‑05 | 1,000 | [Paper](https://arxiv.org/abs/2505.07473) · [GitHub](https://github.com/bytedance/web-bench) · [HF](https://huggingface.co/datasets/bytedance-research/Web-Bench) |
| **WebGen-Bench** | 2025‑05 | 101 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/6841eed8bb6a2ec49e49235c8115efee-Abstract-Datasets_and_Benchmarks_Track.html) · [GitHub](https://github.com/mnluzimu/WebGen-Bench) · [HF](https://huggingface.co/datasets/luzimu/WebGen-Bench) |
| **WebDev Arena** | 2025‑03 | Live | [Site](https://lmarena.ai) · [HF](https://huggingface.co/datasets/lmarena-ai/arena-webdev-correctness) |
| **Interaction2Code** | 2024‑11 | 375 | [Paper](https://arxiv.org/abs/2411.03292) · [GitHub](https://github.com/WebPAI/Interaction2Code) · [HF](https://huggingface.co/datasets/whale99/Interaction2Code) |
| **Design2Code** | 2024‑03 | 484 | [Paper](https://arxiv.org/abs/2403.03163) · [GitHub](https://github.com/NoviScl/Design2Code) · [HF](https://huggingface.co/datasets/SALT-NLP/Design2Code) |

### Cybersecurity

| Benchmark | Date | # Tasks | Links |
|---|---|---:|---|
| **SEC-bench Pro** | 2026‑05 | 344 | [Paper](https://arxiv.org/abs/2605.26548) · [GitHub](https://github.com/SEC-bench/SEC-bench) · [HF](https://huggingface.co/datasets/SEC-bench/SEC-bench-Pro) |
| **CyberGym** | 2025‑06 | 1,507 | [Paper](https://arxiv.org/abs/2506.02548) · [GitHub](https://github.com/sunblaze-ucb/cybergym) · [HF](https://huggingface.co/datasets/sunblaze-ucb/cybergym) · [Site](https://cybergym.io) |
| **SEC-bench** | 2025‑06 | 200 | [Paper](https://arxiv.org/abs/2506.11791) · [GitHub](https://github.com/SEC-bench/SEC-bench) · [HF](https://huggingface.co/datasets/SEC-bench/SEC-bench) |
| **BountyBench** | 2025‑05 | 40 | [Paper](https://arxiv.org/abs/2505.15216) · [GitHub](https://github.com/bountybench/bountybench) |
| **Cybench** | 2024‑08 | 40 | [Paper](https://arxiv.org/abs/2408.08926) · [GitHub](https://github.com/andyzorigin/cybench) · [Site](https://cybench.github.io/) |

### Scientific

| Benchmark | Date | # Tasks | Links |
|---|---|---:|---|
| **Into the Unknown** | 2026‑10 | 15 | [Paper](https://arxiv.org/abs/2610.19159) · [GitHub](https://github.com/prometheus-eval/into-the-unknown) · [HF](https://huggingface.co/datasets/prometheus-eval/into-the-unknown) |
| **SciCode-Verified (test)** | 2026‑08 | 65 | [Paper](https://arxiv.org/abs/2608.04975) · [GitHub](https://github.com/flyingwagner/scicode-verified) · [HF](https://huggingface.co/datasets/shhu2001/SciCode-Verified) |
| **Terminal-Bench-Science (v0.1)** | 2026‑08 | 70 | [GitHub](https://github.com/harbor-framework/terminal-bench-science) · [Site](https://terminal-bench-science.ai) |
| **KernelBench-Verified** | 2026‑07 | 250 | [Paper](https://arxiv.org/abs/2607.16241) · [GitHub](https://github.com/facebookresearch/kernel_bench_verified) |
| **FIRE-Bench Verified** | 2026‑02 | 35 | [Paper](https://proceedings.mlr.press/v306/wang26d.html) · [GitHub](https://github.com/maitrix-org/FIRE-Bench) · [HF](https://huggingface.co/datasets/silence-suzuki/FIRE-Bench-verified) |
| **AlgoTune** | 2025‑07 | 154 | [Paper](https://arxiv.org/abs/2507.15887) · [GitHub](https://github.com/oripress/AlgoTune) |
| **DABstep** | 2025‑06 | 450 | [Paper](https://arxiv.org/abs/2506.23719) · [HF](https://huggingface.co/datasets/adyen/DABstep) |
| **PaperBench** | 2025‑04 | 20 | [Paper](https://arxiv.org/abs/2504.01848) · [GitHub](https://github.com/openai/frontier-evals) |
| **KernelBench** | 2025‑02 | 250 | [Paper](https://arxiv.org/abs/2502.10517) · [GitHub](https://github.com/ScalingIntelligence/KernelBench) |
| **MLGym-Bench** | 2025‑02 | 13 | [Paper](https://arxiv.org/abs/2502.14499) · [GitHub](https://github.com/facebookresearch/MLGym) |
| **TritonBench** | 2025‑02 | 184 | [Paper](https://arxiv.org/abs/2502.14752) |
| **RE-Bench** | 2024‑11 | 7 | [Paper](https://arxiv.org/abs/2411.15114) · [GitHub](https://github.com/METR/RE-Bench) |
| **Spider 2.0** | 2024‑11 | 632 | [Paper](https://arxiv.org/abs/2411.07763) · [GitHub](https://github.com/xlang-ai/Spider2) · [HF](https://huggingface.co/datasets/xlangai/spider2-lite) |
| **DA-Code** | 2024‑10 | 500 | [Paper](https://arxiv.org/abs/2410.07331) · [GitHub](https://github.com/yiyihum/da-code) · [HF](https://huggingface.co/datasets/Luo2003/DA-Code) |
| **MLE-bench** | 2024‑10 | 75 | [Paper](https://arxiv.org/abs/2410.07095) · [GitHub](https://github.com/openai/mle-bench) |
| **ScienceAgentBench Verified** | 2024‑10 | 102 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/file/f12b4df26344f3be803c06b555252efe-Paper-Conference.pdf) · [GitHub](https://github.com/OSU-NLP-Group/ScienceAgentBench) · [HF](https://huggingface.co/datasets/osunlp/ScienceAgentBench) |
| **CORE-Bench-Hard** | 2024‑09 | 90 | [Paper](https://arxiv.org/abs/2409.11363) · [GitHub](https://github.com/siegelz/core-bench) · [HF](https://huggingface.co/datasets/siegelz/core-bench) |
| **DSBench** | 2024‑09 | 540 | [Paper](https://arxiv.org/abs/2409.07703) · [GitHub](https://github.com/LiqiangJing/DSBench) |
| **SciCode** | 2024‑07 | 80 | [Paper](https://arxiv.org/abs/2407.13168) · [GitHub](https://github.com/scicode-bench/SciCode) · [HF](https://huggingface.co/datasets/SciCode1/SciCode) |
| **MLAgentBench** | 2023‑10 | 13 | [Paper](https://arxiv.org/abs/2310.03302) · [GitHub](https://github.com/snap-stanford/MLAgentBench) |

## Paper List

Papers are grouped by **Construction Mechanism** (how raw evidence is turned into executable tasks) and tagged by **Information Source** (what raw evidence each synthesis branch draws on). Studies spanning multiple synthesis branches appear under each corresponding mechanism and are marked with `‡`.

**Construction Mechanisms**

| Mechanism | Core Definition |
|---|---|
| **[Reconstruction](#reconstruction)** | Derives tasks from historical engineering activities or interaction records, recovering existing objectives, initial states, and verification criteria rather than formulating new ones. |
| **[Fault Injection and Feature Removal](#fault-injection-and-feature-removal)** | Creates new repair or implementation tasks by deliberately introducing defects or removing functionality in working systems, using their original behaviors as references for objectives and verification. |
| **[Design and Instantiation](#design-and-instantiation)** | Formulates new task objectives around target capabilities, requirements, knowledge, or environmental contexts, and establishes or adapts corresponding execution environments and verifiers. |
| **[Reference-based Reproduction](#reference-based-reproduction)** | Extracts requirements from existing or synthesized reference artifacts (codebases, UIs, prototypes, or papers) used as targets—rather than implementations to modify—and establishes execution environments to reproduce their functionality, behavior, or appearance. |
| **[Evolution](#evolution)** | Takes existing task instances as seeds and systematically modifies requirements, constraints, execution workflows, or interaction structures to vary task complexity and capability demands. |

**Information Sources** *(Source column)*

- `R` **Repositories & Environments** — codebases, development histories (issues, commits, PRs, CVEs), working implementations, tests, and existing execution environments.
- `K` **Specifications & Knowledge** — textual requirements, visual designs, product references, technical docs, skill descriptions, usage scenarios, and user personas.
- `T` **Interaction Traces** — historical human/agent interaction records, terminal workflows, or solver rollout feedback collected during synthesis.
- `P` **Existing Tasks** — conventional programming/computational problems adapted into agent tasks, or existing executable task instances used as seeds.

### Reconstruction

**Mechanism:** Derives tasks from historical engineering activities (issues, commits, PRs, CVEs) or interaction records, recovering existing objectives, initial execution states, and verification criteria rather than formulating new ones.

| Paper | Source | Links |
|---|:---:|---|
| **[Trace2Eval]** Trace2Eval: Contextualized Evaluation of Coding Agents from Real-World Traces | `T` | [arXiv 2026‑11](https://arxiv.org/abs/2611.06506) |
| **[FeatureArc]** FeatureArc: Benchmarking Coding Agents on Evolving Features | `R` | [arXiv 2026‑10](https://arxiv.org/abs/2610.37434) |
| **[SWE-Stream]** SWE-Stream: Scaling Executable Training Data for SWE Agents via Progressive Construction and Elastic Streaming | `R` | [arXiv 2026‑10](https://arxiv.org/abs/2610.20193) |
| **[Terminal-Universe] ‡** Terminal-Universe: Turning Agent Trajectories into Scalable Terminal Environments | `T` | [arXiv 2026‑09](https://arxiv.org/abs/2609.04148) |
| **[Active-SWE]** Active-SWE: Benchmarking Coding Agents for Proactive Bug Fixing without Issue Reports | `R` | [arXiv 2026‑08](https://arxiv.org/abs/2608.04682) · [Code](https://github.com/XLearning-SCU/Active-SWE) · [Dataset](https://huggingface.co/datasets/XLearning-SCU/Active-SWE) |
| **[Change2Task]** Change2Task: From Repository Changes to Executable Coding Agent Tasks and Environments | `R` | [arXiv 2026‑07](https://arxiv.org/abs/2607.28591) |
| **[SWE-Together]** SWE-Together: Evaluating Coding Agents in Interactive User Sessions | `R` `T` | [arXiv 2026‑06](https://arxiv.org/abs/2606.29957) · [Code](https://github.com/Togetherbench/SWE-Together) · [Dataset](https://huggingface.co/datasets/yfwu/SWE-Together) |
| **[SEC-bench Pro]** SEC-bench Pro: Can Language Models Solve Long-Horizon Software Security Tasks? | `R` | [arXiv 2026‑05](https://arxiv.org/abs/2605.26548) · [Code](https://github.com/SEC-bench/SEC-bench) · [Dataset](https://huggingface.co/datasets/SEC-bench/SEC-bench-Pro) |
| **[TerminalWorld]** TerminalWorld: Benchmarking Agents on Real-World Terminal Tasks | `T` | [arXiv 2026‑05](https://arxiv.org/abs/2605.22535) · [Code](https://github.com/terminalworld/TerminalWorld) · [Dataset](https://huggingface.co/datasets/terminalworld/TerminalWorld) |
| **[SWE-STEPS]** Beyond Isolated Tasks: A Framework for Evaluating Coding Agents on Sequential Software Evolution | `R` | [arXiv 2026‑04](https://arxiv.org/abs/2604.03035) |
| **[BeyondSWE] ‡** BeyondSWE: Can Current Code Agent Survive Beyond Single-Repo Bug Fixing? | `R` | [arXiv 2026‑03](https://arxiv.org/abs/2603.03194) · [Code](https://github.com/AweAI-Team/BeyondSWE) · [Dataset](https://huggingface.co/datasets/AweAI-Team/BeyondSWE) |
| **[daVinci-Env]** daVinci-Env: Open SWE Environment Synthesis at Scale | `R` | [arXiv 2026‑03](https://arxiv.org/abs/2603.13023) · [Code](https://github.com/GAIR-NLP/OpenSWE) · [Dataset](https://huggingface.co/datasets/GAIR/OpenSWE) |
| **[SWE-Next]** SWE-Next: Scalable Real-World Software Engineering Tasks for Agents | `R` | [arXiv 2026‑03](https://arxiv.org/abs/2603.20691) · [Code](https://github.com/TIGER-AI-Lab/SWE-Next) · [Dataset](https://huggingface.co/datasets/TIGER-Lab/SWE-Next) |
| **[OmniCode] ‡** OmniCode: A Benchmark for Evaluating Software Development Agents | `R` | [ACL 2026 Findings](https://aclanthology.org/2026.findings-acl.2020/) · [Code](https://github.com/seal-research/OmniCode) · [Dataset](https://huggingface.co/datasets/seal-research/OmniCode) |
| **[Scale-SWE]** Immersion in the GitHub Universe: Scaling Coding Agents to Mastery | `R` | [arXiv 2026‑02](https://arxiv.org/abs/2602.09892) · [Code](https://github.com/AweAI-Team/ScaleSWE) · [Dataset](https://huggingface.co/datasets/AweAI-Team/Scale-SWE) |
| **[SWE-rebench V2]** SWE-rebench V2: Language-Agnostic SWE Task Collection at Scale | `R` | [ICML 2026](https://proceedings.mlr.press/v306/badertdinov26a.html) · [Code](https://github.com/SWE-rebench/SWE-rebench-V2) · [Dataset](https://huggingface.co/datasets/nebius/SWE-rebench-V2) |
| **[SWE-Universe]** SWE-Universe: Scale Real-World Verifiable Environments to Millions | `R` | [arXiv 2026‑02](https://arxiv.org/abs/2602.02361) |
| **[SWE-Lego] ‡** SWE-Lego: Pushing the Limits of Supervised Fine-tuning for Software Issue Resolving | `R` | [arXiv 2026‑01](https://arxiv.org/abs/2601.01426) · [Code](https://github.com/SWE-Lego/SWE-Lego) · [Dataset](https://huggingface.co/SWE-Lego) |
| **[SWE-Bench++]** SWE-Bench++: A Framework for the Scalable Generation of Software Engineering Benchmarks from Open-Source Repositories | `R` | [arXiv 2025‑12](https://arxiv.org/abs/2512.17419) · [Code](https://github.com/TuringEnterprises/SWE-Bench-plus-plus) · [Dataset](https://huggingface.co/datasets/TuringEnterprises/SWE-Bench-plus-plus) |
| **[SWE-EVO]** SWE-EVO: Benchmarking Coding Agents in Long-Horizon Software Evolution Scenarios | `R` | [arXiv 2025‑12](https://arxiv.org/abs/2512.18470) · [Code](https://github.com/SWE-EVO/SWE-EVO) · [Dataset](https://github.com/SWE-EVO/SWE-EVO/tree/main/hf_out/hf_dataset) |
| **[CTF-Dojo]** Training Language Model Agents to Find Vulnerabilities with CTF-Dojo | `R` | [ICML 2026](https://arxiv.org/abs/2508.18370) · [Code](https://github.com/amazon-science/CTF-Dojo) |
| **[CyberGym]** CyberGym: Evaluating AI Agents' Real-World Cybersecurity Capabilities at Scale | `R` | [ICLR 2026](https://arxiv.org/abs/2506.02548) · [Code](https://github.com/sunblaze-ucb/cybergym) · [Dataset](https://huggingface.co/datasets/sunblaze-ucb/cybergym) |
| **[SEC-bench]** SEC-bench: Automated Benchmarking of LLM Agents on Real-World Software Security Tasks | `R` | [NeurIPS 2025](https://arxiv.org/abs/2506.11791) · [Code](https://github.com/SEC-bench/SEC-bench) · [Dataset](https://huggingface.co/datasets/SEC-bench/SEC-bench) |
| **[SWE-Factory]** SWE Data Construction, Automatically! | `R` | [TOSEM 2026](https://doi.org/10.1145/3797119) · [Code](https://github.com/DeepSoftwareAnalytics/swe-factory) · [Dataset](https://huggingface.co/datasets/SWE-Factory/SWE-Factory-Gym) |
| **[SWE-bench-Live]** SWE-bench Goes Live! | `R` | [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/file/d83c4a745789690f82e86d0ef752ae7c-Paper-Datasets_and_Benchmarks_Track.pdf) · [Code](https://github.com/microsoft/SWE-bench-Live) · [Dataset](https://huggingface.co/datasets/SWE-bench-Live/SWE-bench-Live) |
| **[SWE-rebench]** SWE-rebench: An Automated Pipeline for Task Collection and Decontaminated Evaluation of Software Engineering Agents | `R` | [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/file/21bec6ace947b1b58967b945c8ac0f10-Paper-Datasets_and_Benchmarks_Track.pdf) · [Code](https://github.com/SWE-rebench/SWE-bench-fork) · [Dataset](https://huggingface.co/datasets/nebius/SWE-rebench) |
| **[R2E-Gym]** R2E-Gym: Procedural Environment Generation and Hybrid Verifiers for Scaling Open-Weights SWE Agents | `R` | [COLM 2025](https://openreview.net/forum?id=7evvwwdo3z) · [Code](https://github.com/R2E-Gym/R2E-Gym) · [Dataset](https://huggingface.co/datasets/R2E-Gym/R2E-Gym-Subset) |
| **[SWE-smith] ‡** SWE-smith: Scaling Data for Software Engineering Agents | `R` | [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/file/8b86cf5ace600c48fd188efbb8dedec8-Paper-Datasets_and_Benchmarks_Track.pdf) · [Code](https://github.com/SWE-bench/SWE-smith) · [Dataset](https://huggingface.co/datasets/SWE-bench/SWE-smith) |
| **[SetupAgent]** Automated Benchmark Generation for Repository-Level Coding Tasks | `R` | [arXiv 2025‑03](https://arxiv.org/abs/2503.07701) |
| **[SWE-Gym]** Training Software Engineering Agents and Verifiers with SWE-Gym | `R` | [ICML 2025](https://proceedings.mlr.press/v267/pan25g.html) · [Code](https://github.com/SWE-Gym/SWE-Gym) · [Dataset](https://huggingface.co/datasets/SWE-Gym/SWE-Gym) |
| **[SWE-bench]** SWE-bench: Can Language Models Resolve Real-world Github Issues? | `R` | [ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/file/edac78c3e300629acfe6cbe9ca88fb84-Paper-Conference.pdf) · [Code](https://github.com/SWE-bench/SWE-bench) · [Dataset](https://huggingface.co/datasets/SWE-bench/SWE-bench) |

### Fault Injection and Feature Removal

**Mechanism:** Creates new repair or implementation tasks by deliberately introducing code/environment defects or removing existing functionality in working systems, while using their original behaviors as references for task objectives and verification.

| Paper | Source | Links |
|---|:---:|---|
| **[SWE-at-Scale]** SWE-at-Scale: Scalable Issue Synthesis from Historical Bug Fixes | `R` | [arXiv 2026‑10](https://arxiv.org/abs/2610.21359) · [Code](https://github.com/cslsolow/SWE-at-scale) · [Dataset](https://huggingface.co/datasets/SWE-at-Scale/SWE-at-Scale) |
| **[SWE-Misbehavior] ‡** SWE-MISBEHAVIOR: Benchmarking and Mitigating Boundary Violations in Software Coding Agents | `R` | [arXiv 2026‑10](https://arxiv.org/abs/2610.18206) · [Code](https://github.com/dxlong2000/SWE-Misbehavior) · [Dataset](https://huggingface.co/datasets/duc-anh-2002/SWE-Misbehavior) |
| **[SWE-Nexus]** SWE-Nexus: Automated Composition of Software Engineering Tasks from Test Execution | `R` | [arXiv 2026‑10](https://arxiv.org/abs/2610.20038) |
| **[Code4Scene] ‡** Code4Scene: Benchmarking Coding Agents for Constructing and Editing 3D Scenes | `R` | [arXiv 2026‑09](https://arxiv.org/abs/2609.36777) · [Code](https://github.com/SimWorld-AI/Code4Scene) |
| **[Socratic-SWE]** Socratic-SWE: Self-Evolving Coding Agents via Trace-Derived Agent Skills | `R` `T` | [arXiv 2026‑06](https://arxiv.org/abs/2606.07412) |
| **[SWE-TRACE]** SWE-TRACE: Optimizing Long-Horizon SWE Agents Through Rubric Process Reward Models and Heuristic Test-Time Scaling | `R` | [arXiv 2026‑04](https://arxiv.org/abs/2604.14820) |
| **[SWE-Hub]** SWE-Hub: A Unified Production System for Scalable, Executable Software Engineering Tasks | `R` | [arXiv 2026‑03](https://arxiv.org/abs/2603.00575) |
| **[CLI-Gym]** CLI-Gym: Scalable CLI Task Generation via Agentic Environment Inversion | `R` | [arXiv 2026‑02](https://arxiv.org/abs/2602.10999) · [Code](https://github.com/LiberCoders/CLI-Gym) · [Dataset](https://huggingface.co/datasets/LiberCoders/CLI-Gym) |
| **[FeatureBench] ‡** FeatureBench: Benchmarking Agentic Coding for Complex Feature Development | `R` | [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/25203d1cc8c58381eab578f4fcf9c4f8-Abstract-Conference.html) · [Code](https://github.com/LiberCoders/FeatureBench) · [Dataset](https://huggingface.co/datasets/LiberCoders/FeatureBench) |
| **[SWE-Lego] ‡** SWE-Lego: Pushing the Limits of Supervised Fine-tuning for Software Issue Resolving | `R` | [arXiv 2026‑01](https://arxiv.org/abs/2601.01426) · [Code](https://github.com/SWE-Lego/SWE-Lego) · [Dataset](https://huggingface.co/SWE-Lego) |
| **[Self-Play SWE-RL] ‡** Toward Training Superintelligent Software Agents through Self-Play SWE-RL | `R` | [ICML 2026](https://proceedings.mlr.press/v306/wei26x.html) |
| **[SWE-Playground] ‡** Training Versatile Coding Agents in Synthetic Environments | `R` | [arXiv 2025‑12](https://arxiv.org/abs/2512.12216) · [Dataset](https://huggingface.co/datasets/StephenZhu/SWE-Play-trajectories) |
| **[BugPilot]** BugPilot: Complex Bug Generation for Efficient Learning of SWE Skills | `R` | [arXiv 2025‑10](https://arxiv.org/abs/2510.19898) |
| **[SWE-Mirror]** SWE-Mirror: Scaling Issue-Resolving Datasets by Mirroring Issues Across Repositories | `R` | [arXiv 2025‑09](https://arxiv.org/abs/2509.08724) |
| **[SWE-Flow]** Synthesizing Software Engineering Data in a Test-Driven Manner | `R` | [ICML 2025](https://proceedings.mlr.press/v267/zhang25cn.html) |
| **[SWE-smith] ‡** SWE-smith: Scaling Data for Software Engineering Agents | `R` | [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/file/8b86cf5ace600c48fd188efbb8dedec8-Paper-Datasets_and_Benchmarks_Track.pdf) · [Code](https://github.com/SWE-bench/SWE-smith) · [Dataset](https://huggingface.co/datasets/SWE-bench/SWE-smith) |
| **[SWE-Synth]** Synthetic Repo-level Bug Dataset for Training Automated Program Repair Models | `R` | [FSE 2026](https://doi.org/10.1145/3744916.3764562) · [Code](https://github.com/FSoft-AI4Code/SWE-Synth) · [Dataset](https://huggingface.co/datasets/swesynth/SWE-Synth) |
| **[Commit0]** Commit0: Library Generation from Scratch | `R` | [arXiv 2024‑12](https://arxiv.org/abs/2412.01769) · [Code](https://github.com/commit-0/commit0) · [Dataset](https://huggingface.co/datasets/wentingzhao/commit0_combined) |
| **[R2E]** R2E: Turning any Github Repository into a Programming Agent Environment | `R` | [ICML 2024](https://proceedings.mlr.press/v235/jain24c.html) |

### Design and Instantiation

**Mechanism:** Formulates new task objectives around target capabilities, requirements, knowledge, or environmental contexts, and establishes or adapts corresponding execution environments and verifiers.

| Paper | Source | Links |
|---|:---:|---|
| **[DEPTH]** Is Your Long-Horizon Benchmark Really Deep? Measuring and Synthesizing Depth in Terminal Tasks | `R` | [arXiv 2026‑11](https://arxiv.org/abs/2611.01927) |
| **[EvoProbe]** EvoProbe: Evaluation-Driven Benchmark Evolution for LLM Agents | `K` `T` | [arXiv 2026‑10](https://arxiv.org/abs/2610.19433) |
| **[SWE-Misbehavior] ‡** SWE-MISBEHAVIOR: Benchmarking and Mitigating Boundary Violations in Software Coding Agents | `R` | [arXiv 2026‑10](https://arxiv.org/abs/2610.18206) · [Code](https://github.com/dxlong2000/SWE-Misbehavior) · [Dataset](https://huggingface.co/datasets/duc-anh-2002/SWE-Misbehavior) |
| **[TerminalHorizon] ‡** Scaling Agentic Data for Long-Horizon Terminal Intelligence | `K` | [arXiv 2026‑10](https://arxiv.org/abs/2610.13166) · [Dataset](https://huggingface.co/datasets/shunzou05/TerminalHorizon-Environment) · [Project](https://zs1314.github.io/TerminalHorizon/) |
| **[Tev]** Tev: Scaling Long-Horizon Agentic Environments with Dense Progress Rewards | `K` | [arXiv 2026‑10](https://arxiv.org/abs/2610.18868) |
| **[When Terminal-Agent Training Stalls]** When Terminal-Agent Training Stalls: Demystifying Data Generation and Verification Challenge | `K` | [arXiv 2026‑10](https://arxiv.org/abs/2610.02405) |
| **[WorkBorne]** WorkBorne: Discovering Agentic Tasks from Real-World Artifact Transitions | `R` `K` | [arXiv 2026‑10](https://arxiv.org/abs/2610.14915) |
| **[FrogNano] ‡** FrogNano: Training a 4B Coding Agent via Online Task Synthesis | `R` | [arXiv 2026‑09](https://arxiv.org/abs/2609.07925) |
| **[Skill2Env] ‡** Skill2Env: Capability-Oriented Environment Synthesis from Skills for General Agents | `K` | [arXiv 2026‑09](https://arxiv.org/abs/2609.33772) |
| **[Terminal-Universe] ‡** Terminal-Universe: Turning Agent Trajectories into Scalable Terminal Environments | `T` | [arXiv 2026‑09](https://arxiv.org/abs/2609.04148) |
| **[WebCraftBench]** WebCraftBench: Evaluating Web Application Generation from a Software Testing Perspective | `K` | [arXiv 2026‑09](https://arxiv.org/abs/2609.15387) |
| **[CalibForge] ‡** CalibForge: Adversarial Solver Calibration for Scaling Learnable Terminal Tasks | `K` | [arXiv 2026‑08](https://arxiv.org/abs/2608.06352) · [Code](https://github.com/AweAI-Team/CalibForge) · [Dataset](https://huggingface.co/datasets/AweAI-Team/CalibForge) |
| **[FACET]** FACET: Preserving Source Intent and Executable State in Terminal Task Synthesis | `K` | [arXiv 2026‑08](https://arxiv.org/abs/2608.18580) · [Code](https://github.com/StoKou/FACET-Terminal) · [Dataset](https://huggingface.co/datasets/FACET-Terminal/FACET-Terminal-Tasks-6k) |
| **[Meta-Task]** Meta-Task: Turning Terminal Task Synthesis into a Terminal Task for Scalable Agent Training | `K` | [arXiv 2026‑07](https://arxiv.org/abs/2607.27929) · [Code](https://github.com/goodmanpzh/meta-task) · [Dataset](https://huggingface.co/datasets/saulpzh/Meta-Task-Data) |
| **[NexForge]** NexForge: Scaling Agent Capabilities through Requirement-Driven Task Synthesis for LLMs | `K` | [arXiv 2026‑07](https://arxiv.org/abs/2607.14186) |
| **[SETA-Synth] ‡** SETA: Scaling Environments for Terminal Agents | `K` | [arXiv 2026‑07](https://arxiv.org/abs/2607.10891) · [Dataset](https://huggingface.co/datasets/camel-ai/SETA-Env) |
| **[CLI-Universe]** CLI-Universe: Towards Verifiable Task Synthesis Engine for Terminal Agents | `K` | [arXiv 2026‑06](https://arxiv.org/abs/2606.22883) |
| **[SWE-Future]** SWE-Future: Forecast-Conditioned Data Synthesis for Future-Oriented Software Engineering Agents | `R` | [arXiv 2026‑06](https://arxiv.org/abs/2606.18733) |
| **[Terminal-Lego]** What Makes Interaction Trajectories Effective for Training Terminal Agents? | `K` | [arXiv 2026‑06](https://arxiv.org/abs/2606.03461) · [Code](https://github.com/SWE-Lego/terminal-lego) · [Dataset](https://huggingface.co/datasets/Lego-X/Terminal-Lego-15k) |
| **[Tmax]** Tmax: A simple recipe for terminal agents | `K` | [arXiv 2026‑06](https://arxiv.org/abs/2606.23321) · [Code](https://github.com/hamishivi/tmax) · [Dataset](https://huggingface.co/datasets/TMaxxx/tmax-13k-v1.1-harbor) |
| **[LiteCoder-Terminal]** LiteCoder-Terminal: Scaling Long-Horizon Terminal Environments for Learning Language Agents | `K` | [arXiv 2026‑05](https://arxiv.org/abs/2605.29559) · [Code](https://github.com/icip-cas/LiteCoder) · [Dataset](https://huggingface.co/datasets/Lite-Coder/LiteCoder-Terminal-RL-preview) |
| **[Terminal-World]** Terminal-World: Scaling Terminal-Agent Environments via Agent Skills | `K` | [arXiv 2026‑05](https://arxiv.org/abs/2605.20876) |
| **[SkillSynth]** Toward Scalable Terminal Task Synthesis via Skill Graphs | `K` | [arXiv 2026‑04](https://arxiv.org/abs/2604.25727) |
| **[OmniCode] ‡** OmniCode: A Benchmark for Evaluating Software Development Agents | `R` | [ACL 2026 Findings](https://aclanthology.org/2026.findings-acl.2020/) · [Code](https://github.com/seal-research/OmniCode) · [Dataset](https://huggingface.co/datasets/seal-research/OmniCode) |
| **[TermiGen]** TermiGen: High-Fidelity Environment and Robust Trajectory Synthesis for Terminal Agents | `K` | [arXiv 2026‑02](https://arxiv.org/abs/2602.07274) · [Code](https://github.com/ucsb-mlsec/terminal-bench-env) · [Dataset](https://github.com/ucsb-mlsec/terminal-bench-env/tree/dc329464161db64b0c670f46fa39b62e4719dddd/environments_harbor) |
| **[Terminal-Task-Gen]** On Data Engineering for Scaling LLM Terminal Capabilities | `K` `P` | [arXiv 2026‑02](https://arxiv.org/abs/2602.21193) · [Dataset](https://huggingface.co/datasets/nvidia/Nemotron-Terminal-Synthetic-Tasks) |
| **[TerminalTraj]** Large-Scale Terminal Agentic Trajectory Generation from Dockerized Environments | `R` `K` | [ICML 2026](https://proceedings.mlr.press/v306/wu26ad.html) · [Code](https://github.com/multimodal-art-projection/TerminalTraj) · [Dataset](https://huggingface.co/datasets/m-a-p/TerminalTraj-5k-instances) |
| **[Endless Terminals]** Endless Terminals: Scaling RL Environments for Terminal Agents | `K` | [arXiv 2026‑01](https://arxiv.org/abs/2601.16443) · [Code](https://github.com/kanishkg/endless-terminals) · [Dataset](https://huggingface.co/datasets/obiwan96/endless-terminals) |
| **[RepoGenesis] ‡** RepoGenesis: Benchmarking End-to-End Microservice Generation from Readme to Repository | `K` | [ACL 2026](https://aclanthology.org/2026.acl-long.415/) · [Code](https://github.com/microsoft/DKI_LLM/tree/main/RepoGenesis) |
| **[SWE-Playground] ‡** Training Versatile Coding Agents in Synthetic Environments | `K` | [arXiv 2025‑12](https://arxiv.org/abs/2512.12216) · [Dataset](https://huggingface.co/datasets/StephenZhu/SWE-Play-trajectories) |
| **[WebGen-Bench]** WebGen-Bench: Evaluating LLMs on Generating Interactive and Functional Websites from Scratch | `K` | [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/6841eed8bb6a2ec49e49235c8115efee-Abstract-Datasets_and_Benchmarks_Track.html) · [Code](https://github.com/mnluzimu/WebGen-Bench) · [Dataset](https://huggingface.co/datasets/luzimu/WebGen-Bench_train_data) |

### Reference-based Reproduction

**Mechanism:** Extracts requirements from existing or synthesized reference artifacts (codebases, UIs, prototypes, or papers) used as targets—rather than implementations to modify—and establishes execution environments to reproduce their functionality, behavior, or appearance.

| Paper | Source | Links |
|---|:---:|---|
| **[NL2Repo-Pro]** NL2Repo-Pro: Benchmarking Multilingual Production-Scale Library Development Feature by Feature | `R` | [arXiv 2026‑11](https://arxiv.org/abs/2611.38050) · [Code](https://github.com/TokenWave-AI/NL2Repo-Pro) · [Dataset](https://huggingface.co/datasets/Tokenwave-AI/NL2Repo-Pro) |
| **[Code4Scene] ‡** Code4Scene: Benchmarking Coding Agents for Constructing and Editing 3D Scenes | `R` | [arXiv 2026‑09](https://arxiv.org/abs/2609.36777) · [Code](https://github.com/SimWorld-AI/Code4Scene) |
| **[E2E-SWE]** E2E-SWE: Benchmarking LLMs on Building Working Codebases from Scratch | `R` | [arXiv 2026‑09](https://arxiv.org/abs/2609.38335) · [Code](https://github.com/facebookresearch/E2E-SWE) |
| **[Terminal-Universe] ‡** Terminal-Universe: Turning Agent Trajectories into Scalable Terminal Environments | `T` | [arXiv 2026‑09](https://arxiv.org/abs/2609.04148) |
| **[Zero2Repo]** Zero2Repo: Can Coding Agents Build Repositories from Scratch? | `R` | [arXiv 2026‑09](https://arxiv.org/abs/2609.38269) · [Code](https://github.com/Gradient-Data/Zero2Repo) · [Dataset](https://huggingface.co/datasets/Amorth710/Zero2repo_Trajectory) |
| **[DeNovoSWE]** DeNovoSWE: Scaling Long-Horizon Environments for Generating Entire Repositories from Scratch | `R` | [arXiv 2026‑06](https://arxiv.org/abs/2606.10728) · [Code](https://github.com/AweAI-Team/DeNovoSWE) · [Dataset](https://huggingface.co/datasets/AweAI-Team/DeNovoSWE) |
| **[RepoZero]** RepoZero: Can LLMs Generate a Code Repository from Scratch? | `R` | [arXiv 2026‑05](https://arxiv.org/abs/2605.07122) · [Code](https://github.com/JesseZZZZZ/RepoZero) · [Dataset](https://huggingface.co/datasets/PKU-Wu-Lab/RepoZero-C2Rust) |
| **[VISTA]** VISTA: An End-to-End Benchmark for Visual Spec-to-Web-App Coding Agents | `K` | [arXiv 2026‑05](https://arxiv.org/abs/2605.26144) · [Code](https://github.com/kaboider/VISTA_Bench) · [Dataset](https://huggingface.co/datasets/JunJiaGuo/VIS-APP-Bench) |
| **[BeyondSWE] ‡** BeyondSWE: Can Current Code Agent Survive Beyond Single-Repo Bug Fixing? | `R` | [arXiv 2026‑03](https://arxiv.org/abs/2603.03194) · [Code](https://github.com/AweAI-Team/BeyondSWE) · [Dataset](https://huggingface.co/datasets/AweAI-Team/BeyondSWE) |
| **[Vision2Web]** Vision2Web: A Hierarchical Benchmark for Visual Website Development with Agent Verification | `K` | [ICML 2026](https://proceedings.mlr.press/v306/he26n.html) · [Code](https://github.com/zai-org/Vision2Web) · [Dataset](https://huggingface.co/datasets/zai-org/Vision2Web) |
| **[FeatureBench] ‡** FeatureBench: Benchmarking Agentic Coding for Complex Feature Development | `R` | [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/25203d1cc8c58381eab578f4fcf9c4f8-Abstract-Conference.html) · [Code](https://github.com/LiberCoders/FeatureBench) · [Dataset](https://huggingface.co/datasets/LiberCoders/FeatureBench) |
| **[FIRE-Bench]** FIRE-Bench: Evaluating AI Agents on the Rediscovery of Scientific Insights | `K` | [ICML 2026](https://proceedings.mlr.press/v306/wang26d.html) · [Code](https://github.com/maitrix-org/FIRE-Bench) · [Dataset](https://huggingface.co/datasets/silence-suzuki/FIRE-Bench-unverified) |
| **[FullStack-Learn]** FullStack-Agent: Enhancing Agentic Full-Stack Web Coding via Development-Oriented Testing and Repository Back-Translation | `R` | [ICML 2026](https://proceedings.mlr.press/v306/lu26ab.html) · [Code](https://github.com/mnluzimu/FullStack-Agent) |
| **[RepoGenesis] ‡** RepoGenesis: Benchmarking End-to-End Microservice Generation from Readme to Repository | `R` | [ACL 2026](https://aclanthology.org/2026.acl-long.415/) · [Code](https://github.com/microsoft/DKI_LLM/tree/main/RepoGenesis) |
| **[NL2Repo-Bench]** NL2Repo-Bench: Towards Long-Horizon Repository Generation Evaluation of Coding Agents | `R` | [ICML 2026](https://proceedings.mlr.press/v306/ding26j.html) · [Code](https://github.com/multimodal-art-projection/NL2RepoBench) |
| **[E2EDevBench]** Benchmarking and Studying the LLM-based Agent System in End-to-End Software Development | `R` | [arXiv 2025‑11](https://arxiv.org/abs/2511.04064) |
| **[FrontendBench]** FrontendBench: A Benchmark for Evaluating LLMs on Front-End Development via Automatic Evaluation | `K` | [arXiv 2025‑06](https://arxiv.org/abs/2506.13832) |
| **[PaperBench]** PaperBench: Evaluating AI's Ability to Replicate AI Research | `K` | [arXiv 2025‑04](https://arxiv.org/abs/2504.01848) · [Code](https://github.com/openai/frontier-evals) |
| **[ScienceAgentBench]** ScienceAgentBench: Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery | `R` | [ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/f12b4df26344f3be803c06b555252efe-Paper-Conference.pdf) · [Code](https://github.com/OSU-NLP-Group/ScienceAgentBench) · [Dataset](https://huggingface.co/datasets/osunlp/ScienceAgentBench) |
| **[DevEval]** Prompting Large Language Models to Tackle the Full Software Development Lifecycle: A Case Study | `R` | [COLING 2025](https://aclanthology.org/2025.coling-main.502/) · [Code](https://github.com/open-compass/DevEval) |

### Evolution

**Mechanism:** Takes existing task instances as seeds and modifies requirements, introduces constraints, extends execution workflows, or shifts interaction structures (guided by task properties or solver feedback) to vary task complexity and capability demands.

| Paper | Source | Links |
|---|:---:|---|
| **[AutoEnvScaling]** AutoEnvScaling: Automating the Data Flywheel with Terminal Agents | `T` `P` | [arXiv 2026‑10](https://arxiv.org/abs/2610.14163) |
| **[EvoWeb]** EvoWeb: A Benchmark for Coding Agents on Evolving Web Applications | `K` `P` | [arXiv 2026‑10](https://arxiv.org/abs/2610.16402) · [Code](https://github.com/two-delta/EvoWeb) · [Dataset](https://huggingface.co/datasets/TD-Labs/EvoWeb) |
| **[RES]** Recursive Environment Scaling for General Long-Horizon Agents | `P` | [arXiv 2026‑10](https://arxiv.org/abs/2610.16397) |
| **[TerminalHorizon] ‡** Scaling Agentic Data for Long-Horizon Terminal Intelligence | `P` | [arXiv 2026‑10](https://arxiv.org/abs/2610.13166) · [Dataset](https://huggingface.co/datasets/shunzou05/TerminalHorizon-Environment) · [Project](https://zs1314.github.io/TerminalHorizon/) |
| **[Environment Evolution]** Environment Evolution for Terminal Agents | `P` | [arXiv 2026‑09](https://arxiv.org/abs/2609.04128) |
| **[FrogNano] ‡** FrogNano: Training a 4B Coding Agent via Online Task Synthesis | `T` `P` | [arXiv 2026‑09](https://arxiv.org/abs/2609.07925) |
| **[Skill2Env] ‡** Skill2Env: Capability-Oriented Environment Synthesis from Skills for General Agents | `K` `T` `P` | [arXiv 2026‑09](https://arxiv.org/abs/2609.33772) |
| **[Terminal-Universe] ‡** Terminal-Universe: Turning Agent Trajectories into Scalable Terminal Environments | `T` `P` | [arXiv 2026‑09](https://arxiv.org/abs/2609.04148) |
| **[CalibForge] ‡** CalibForge: Adversarial Solver Calibration for Scaling Learnable Terminal Tasks | `T` `P` | [arXiv 2026‑08](https://arxiv.org/abs/2608.06352) · [Code](https://github.com/AweAI-Team/CalibForge) · [Dataset](https://huggingface.co/datasets/AweAI-Team/CalibForge) |
| **[RST]** Recursive Synthesis for Long-Horizon Terminal Tasks | `P` | [arXiv 2026‑08](https://arxiv.org/abs/2608.05466) · [Dataset](https://huggingface.co/datasets/Zhongzhi1228/Recursive-Task-Synthesis) |
| **[SETA-Evol] ‡** SETA: Scaling Environments for Terminal Agents | `T` `P` | [arXiv 2026‑07](https://arxiv.org/abs/2607.10891) · [Dataset](https://huggingface.co/datasets/camel-ai/SETA-Env) |
| **[SWE-INTERACT]** SWE-INTERACT: Reimagining SWE Benchmarks as User-Driven Long-Horizon Coding Sessions | `K` `P` | [arXiv 2026‑06](https://arxiv.org/abs/2606.30573) · [Code](https://github.com/scaleapi/SWE-Interact) · [Dataset](https://github.com/scaleapi/SWE-Interact/tree/main/data/multiturn) |
| **[OmniCode] ‡** OmniCode: A Benchmark for Evaluating Software Development Agents | `P` | [ACL 2026 Findings](https://aclanthology.org/2026.findings-acl.2020/) · [Code](https://github.com/seal-research/OmniCode) · [Dataset](https://huggingface.co/datasets/seal-research/OmniCode) |
| **[Self-Play SWE-RL] ‡** Toward Training Superintelligent Software Agents through Self-Play SWE-RL | `T` `P` | [ICML 2026](https://proceedings.mlr.press/v306/wei26x.html) |

## Contributing

Contributions are welcome! Feel free to open an Issue or submit a Pull Request to add new datasets, benchmarks, or papers, or to update venues, dates, and resource links.
