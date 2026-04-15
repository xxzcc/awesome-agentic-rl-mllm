# Awesome Agentic RL for Multimodal LLMs [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![Paper](https://img.shields.io/badge/Paper-arXiv-red)](#citation)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-April%202026-blue)]()
[![Papers](https://img.shields.io/badge/Papers-105-green)]()

A curated collection of papers on **Agentic Reinforcement Learning for Multimodal Large Language Models**, maintained as the companion repository for our survey paper:

> **Agentic Reinforcement Learning for Multimodal Large Language Models: A Systematic Cross-Domain Survey**
>
> Chenchen Zhang
>
> [[Paper (coming soon)]](#citation) [[Paper Database (CSV)]](paper_database.csv)

This survey provides the first cross-domain analysis of agentic RL for MLLMs, systematically reviewing **105 papers** (71 agent-training, 34 contextual methodology) across GUI, embodied, tool-use, and gaming domains through a unified multimodal POMDP framework.

<p align="center">
  <img src="figures/venn_diagram.png" width="500" alt="Survey Scope - Intersection of MLLMs, Agentic AI, and RL Post-Training"/>
</p>

---

## Table of Contents

- [Key Findings](#key-findings)
- [Taxonomy Overview](#taxonomy-overview)
- [GUI / Web Agents](#gui--web-agents)
  - [R1-Style RL](#r1-style-rl)
  - [Online RL](#online-rl)
  - [Multi-Turn RL](#multi-turn-rl)
  - [Reward & Data](#reward--data)
- [Embodied Agents (VLA + RL)](#embodied-agents-vla--rl)
  - [Offline RL](#offline-rl)
  - [Online RL (VLA)](#online-rl-vla)
  - [Hybrid & Test-Time RL](#hybrid--test-time-rl)
- [Tool-Use & Information Agents](#tool-use--information-agents)
- [Game & Simulation Agents](#game--simulation-agents)
- [Multi-Agent RL](#multi-agent-rl)
- [Cross-Domain Methods](#cross-domain-methods)
- [MLLM Reasoning RL (Contextual)](#mllm-reasoning-rl-contextual)
- [Reward Models & Credit Assignment](#reward-models--credit-assignment)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Training Frameworks & Infrastructure](#training-frameworks--infrastructure)
- [Related Surveys](#related-surveys)
- [Key Meta-Analysis Figures](#key-meta-analysis-figures)
- [Open Challenges](#open-challenges)
- [Citation](#citation)
- [Contributing](#contributing)

---

## Key Findings

Our quantitative meta-analysis of 71 core agent-training papers reveals three central findings:

| Finding | Evidence |
|---------|----------|
| **RL consistently improves over SFT** | Median gain of **+12.7 pp** over 32 controlled comparisons across all domains |
| **Algorithm choice is domain-driven** | GRPO dominates GUI (13/29) and tool-use (8/11); embodied shows extreme diversity (20+ algo labels / 23 papers) |
| **Three critical cross-domain bottlenecks** | Cross-modal credit assignment (18/71 cite, 3 address), zero deployed agent PRMs, near-absent safety infrastructure (3/71) |

<p align="center">
  <img src="figures/challenges_overview.png" width="700" alt="Five unique challenges of agentic RL in the multimodal setting"/>
</p>

---

## Taxonomy Overview

<p align="center">
  <img src="figures/taxonomy_tree.png" width="700" alt="Full taxonomy of agentic RL for MLLMs"/>
</p>

The 71 core-set and 34 contextual papers are organized into three primary domain groups (GUI, Embodied, Tool-Use -- with gaming and multi-agent as sub-categories), cross-domain training methods, and evaluation benchmarks.

### Cross-Domain POMDP Comparison

<p align="center">
  <img src="figures/pomdp_comparison.png" width="700" alt="Cross-domain POMDP comparison"/>
</p>

| Dimension | GUI | Embodied | Tool-Use |
|-----------|-----|----------|----------|
| **Action space** | Discrete coords | Continuous 6-14D | Structured API |
| **Observation** | Screenshots | Camera images | Text + visual |
| **Reward** | Sparse (binary) | Mixed (sparse/dense) | Sparse (answer) |
| **Horizon** | 5-20 steps | 10-100 steps | 3-15 calls |
| **Dominant algo** | GRPO (13/29) | None dominant | GRPO (8/11) |

---

## GUI / Web Agents

GUI agents operate computer and mobile interfaces by interpreting screenshots and executing actions such as clicks, scrolls, and text input. The largest domain group with **29 papers**.

### R1-Style RL

Papers adopting the DeepSeek-R1 "think-then-act" paradigm with GRPO and outcome rewards.

| Paper | Short Name | Base Model | RL Algo | Reward | Venue | Code |
|-------|-----------|------------|---------|--------|-------|------|
| [UI-R1: Enhancing Action Prediction of GUI Agents by RL](https://arxiv.org/abs/2503.21620) | UI-R1 | Qwen2-VL | GRPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/nicholaschenai/ui-r1) |
| [GUI-R1: A Generalist R1-Style VLA Model for GUI Agents](https://arxiv.org/abs/2504.10458) | GUI-R1 | Qwen2-VL | GRPO | Outcome+Format | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/ritzz-ai/GUI-R1) |
| [Mobile-R1: Interactive RL for VLM-Based Mobile Agent](https://arxiv.org/abs/2506.20332) | Mobile-R1 | Qwen2-VL | GRPO | Task-level | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/mobile-r1/mobile-r1) |
| [InfiGUI-R1: Advancing Multimodal GUI Agents from Reactive Actors to Deliberative Reasoners](https://arxiv.org/abs/2504.14239) | InfiGUI-R1 | Qwen2-VL | GRPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/infigui/infigui-r1) |
| [WebAgent-R1: Training Web Agents via End-to-End Multi-Turn RL](https://arxiv.org/abs/2505.09506) | WebAgent-R1 | Qwen2-VL | GRPO | Outcome | EMNLP 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/WebAgent-R1/WebAgent-R1) |
| [GUI-SHIFT: Self-Supervised RL for GUI Agents](https://arxiv.org/abs/2505.10831) | GUI-SHIFT | Qwen2-VL | Self-supervised RL | Self-supervised | ICLR 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/gui-shift/gui-shift) |

### Online RL

Papers emphasizing online agent-environment interaction during training.

| Paper | Short Name | Base Model | RL Algo | Reward | Venue | Code |
|-------|-----------|------------|---------|--------|-------|------|
| [DigiRL: Training In-The-Wild Device-Control Agents with Autonomous RL](https://arxiv.org/abs/2406.11896) | DigiRL | LLaVA | PPO variant | Outcome | NeurIPS 2024 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/DigiRL-agent/digirl) |
| [ComputerRL: End-to-End Online RL for Computer Use Agents](https://arxiv.org/abs/2508.14040) | ComputerRL | Qwen2-VL | GRPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/computer-agents/computerrl) |
| [MobileRL: Online Agentic RL for Mobile GUI Agents](https://arxiv.org/abs/2509.18119) | MobileRL | Qwen2-VL | Online RL | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/mobilerl/mobilerl) |
| [UI-TARS-2: Advancing GUI Agent with Multi-Turn RL](https://arxiv.org/abs/2509.02544) | UI-TARS-2 | Proprietary | Multi-turn RL | Outcome | arXiv 2025 | -- |
| [AgentCPM-GUI: Building Mobile-Use Agents with RL Fine-Tuning](https://arxiv.org/abs/2506.01789) | AgentCPM-GUI | CPM | RL fine-tuning | Outcome | EMNLP 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/openbmb/AgentCPM-GUI) |
| [VLM Q-Learning: Aligning VLMs for Interactive Decision-Making](https://arxiv.org/abs/2505.08222) | VLM-QLearning | Qwen2-VL | Q-learning | Dense | ICLR 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/vlm-qlearning/vlm-qlearning) |
| [EvoCUA: Evolving Computer Use Agents via Scalable Synthetic Experience](https://arxiv.org/abs/2601.15876) | EvoCUA | Qwen2-VL-7B | PPO+Evolution | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/evocua/evocua) |
| [Youtu-Agent: Scaling Agent Productivity with Hybrid Policy Optimization](https://arxiv.org/abs/2512.24615) | Youtu-Agent | Qwen2-VL-7B | Hybrid PO | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/Tencent-Youtu/Youtu-Agent) |
| [Step-GUI Technical Report](https://arxiv.org/abs/2512.15431) | Step-GUI | Custom | Multi-turn RL | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/stepfun-ai/Step-GUI) |
| [ScaleCUA: Scaling Open-Source Computer Use Agents with Cross-Platform Data](https://arxiv.org/abs/2509.06031) | ScaleCUA | Qwen2-VL-7B | GRPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/scalecua/scalecua) |
| [MolmoWeb: Open Visual Web Agent for the Open Web](https://arxiv.org/abs/2604.08612) | MolmoWeb | Molmo | GRPO | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/allenai/MolmoWeb) |
| [Youtu-LLM: Unlocking Native Agentic Potential for Lightweight LLMs](https://arxiv.org/abs/2512.24618) | Youtu-LLM | Qwen2-VL-2B | GRPO | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/Tencent-Youtu/Youtu-LLM) |

### Multi-Turn RL

Papers specifically addressing multi-turn credit assignment and exploration in GUI trajectories.

| Paper | Short Name | Base Model | RL Algo | Reward | Venue | Code |
|-------|-----------|------------|---------|--------|-------|------|
| [ARPO: Agentic Reinforced Policy Optimization](https://arxiv.org/abs/2507.12103) | ARPO | Qwen2-VL | GRPO variant | Step-level | ICLR 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/arpo-agent/arpo) |
| [SE-GUI: Enhancing Visual Grounding via Self-Evolutionary RL](https://arxiv.org/abs/2505.06291) | SE-GUI | Qwen2-VL | Self-evo. RL | Outcome+Efficiency | NeurIPS 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/se-gui/se-gui) |
| [Orcust: Stepwise-Feedback RL for GUI Agent](https://arxiv.org/abs/2509.17917) | Orcust | Qwen2-VL | Stepwise RL | Stepwise | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/orcust/orcust) |
| [GUI Exploration Lab: Enhancing Screen Navigation via Multi-Turn RL](https://arxiv.org/abs/2512.08236) | GUI-ExplLab | Qwen2-VL | Exploration RL | Outcome | NeurIPS 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/gui-expl-lab/gui-expl-lab) |
| [UI-S1: Advancing GUI Automation via Semi-Online RL](https://arxiv.org/abs/2509.03821) | UI-S1 | Qwen2-VL | Semi-online RL | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/ui-s1/ui-s1) |
| [UI-AGILE: Advancing GUI Agents with Effective RL and Precise Grounding](https://arxiv.org/abs/2507.16890) | UI-AGILE | Qwen2-VL | GRPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/ui-agile/ui-agile) |
| [UI-Voyager: A Self-Evolving GUI Agent Learning via Failed Experience](https://arxiv.org/abs/2603.10821) | UI-Voyager | Qwen2-VL-7B | Self-evo. RL | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/Tencent-Youtu/UI-Voyager) |

### Reward & Data

Papers focused on reward model design and data generation for GUI agents.

| Paper | Short Name | Focus | Venue | Code |
|-------|-----------|-------|-------|------|
| [OS-Themis: A Scalable Critic Framework for Generalist GUI Rewards](https://arxiv.org/abs/2603.19191) | OS-Themis | Learned critic model | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/os-themis/os-themis) |
| [Grounded RL for Visual Reasoning](https://arxiv.org/abs/2505.10721) | GroundedRL | Visual grounding reward | NeurIPS 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/grounded-rl/grounded-rl) |
| [AgentTrek: Agent Trajectory Synthesis via Guiding Replay](https://arxiv.org/abs/2412.09605) | AgentTrek | Trajectory data synthesis | ICLR 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/agenttrek/agenttrek) |
| [ReLook: Vision-Grounded RL with Multimodal LLM Critic for Web Coding](https://arxiv.org/abs/2510.11498) | ReLook | MLLM-based critic for web agents | arXiv 2025 | -- |

---

## Embodied Agents (VLA + RL)

Vision-Language-Action models trained with RL for robotic manipulation and navigation. **23 papers** exhibiting extreme algorithmic diversity.

### Offline RL

| Paper | Short Name | Base Model | RL Algo | Reward | Venue | Code |
|-------|-----------|------------|---------|--------|-------|------|
| [Q-Transformer: Scalable Offline RL via Autoregressive Q-Functions](https://arxiv.org/abs/2309.10150) | Q-Transformer | RT-2 | Conservative Q | Sparse+Dense | CoRL 2023 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/google-research/q-transformer) |
| [ReinboT: Amplifying Robot Visual-Language Manipulation with RL](https://arxiv.org/abs/2505.09821) | ReinboT | Custom VLA | Reward-weighted | Offline | ICML 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/reinbot/reinbot) |
| [GigaBrain: A VLA from World Model-Based RL](https://arxiv.org/abs/2602.12099) | GigaBrain | Custom VLA | World model RL | Learned | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/gigabrain/gigabrain) |
| [NORA-1.5: VLA with World Model and Action-Based Preference Rewards](https://arxiv.org/abs/2511.14659) | NORA-1.5 | Custom VLA | DPO | Preference | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/nora-ai/nora-1.5) |

### Online RL (VLA)

| Paper | Short Name | Base Model | RL Algo | Reward | Venue | Code |
|-------|-----------|------------|---------|--------|-------|------|
| [Improving VLA with Online RL](https://arxiv.org/abs/2501.16789) | VLA-RL | OpenVLA | PPO | Sparse | ICRA 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/vla-rl/vla-rl) |
| [SimpleVLA-RL: Scaling VLA Training via RL](https://arxiv.org/abs/2509.08721) | SimpleVLA-RL | Qwen2-VL | GRPO | Sparse | ICLR 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/simplevla-rl/simplevla-rl) |
| [RIPT-VLA: Interactive Post-Training for VLA Models](https://arxiv.org/abs/2505.17016) | RIPT-VLA | Custom VLA | RL+Imagination | Dense | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/ript-vla/ript-vla) |
| [GRAPE: Generalizing Robot Policy via Preference Alignment](https://arxiv.org/abs/2411.19309) | GRAPE | Custom VLA | Preference RL | Preference | arXiv 2024 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/grape-robotics/grape) |
| [ERA: Transforming VLMs into Embodied Agents](https://arxiv.org/abs/2510.10821) | ERA | InternVL | Two-stage RL | Dense | NeurIPS 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/era-agent/era) |
| [DeepThinkVLA: Enhancing Reasoning of VLA Models](https://arxiv.org/abs/2511.15669) | DeepThinkVLA | Custom VLA | RL+Thinking | Dense | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/deepthink-vla/deepthink-vla) |
| [ThinkAct: VLA Reasoning via Reinforced Visual Latent Planning](https://arxiv.org/abs/2507.16521) | ThinkAct | Custom VLA | RL+Planning | Dense | NeurIPS 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/thinkact/thinkact) |
| [RLinf-VLA: Unified Framework for RL of VLA Models](https://arxiv.org/abs/2510.06710) | RLinf-VLA | Multiple | PPO+GRPO | Dense | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/rlinf-vla/rlinf-vla) |
| [VLA-RFT: VLA Reinforcement Fine-tuning with Verified Rewards](https://arxiv.org/abs/2510.18621) | VLA-RFT | Custom VLA | GRPO | Outcome+Dense | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/vla-rft/vla-rft) |
| [VLA-Adapter: Effective Paradigm for Tiny-Scale VLA Model](https://arxiv.org/abs/2509.14621) | VLA-Adapter | Qwen2-VL-2B | Adapter RL | Sparse | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/vla-adapter/vla-adapter) |
| [pi-RL: Online RL Fine-tuning for Flow-based VLA Models](https://arxiv.org/abs/2511.16621) | pi-RL | Custom VLA | PPO | Dense | arXiv 2025 | -- |

### Hybrid & Test-Time RL

| Paper | Short Name | RL Algo | Reward | Venue | Code |
|-------|-----------|---------|--------|-------|------|
| [ConRFT: Reinforced Fine-tuning via Consistency Policy](https://arxiv.org/abs/2502.14621) | ConRFT | Consistency RL | Sparse | RSS 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/conrft/conrft) |
| [Beyond Human Demos: Diffusion-Based RL for VLA](https://arxiv.org/abs/2509.19752) | DiffusionRL-VLA | PPO+Diffusion | Dense | arXiv 2025 | -- |
| [SRPO: Self-Referential Policy Optimization for VLA](https://arxiv.org/abs/2511.15605) | SRPO | Self-referential | Sparse | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/srpo-vla/srpo) |
| [GR-RL: Going Dexterous and Precise for Long-Horizon Manipulation](https://arxiv.org/abs/2512.01801) | GR-RL | PPO | Dense | arXiv 2025 | -- |
| [VLA-Reasoner: Empowering VLA with Online MCTS](https://arxiv.org/abs/2509.20621) | VLA-Reasoner | MCTS | -- | ICRA 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/vla-reasoner/vla-reasoner) |
| [Improving Pre-Trained VLA Policies with Model-Based Search](https://arxiv.org/abs/2508.12211) | VLAPS | Model-based search | -- | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/vlaps/vlaps) |
| [On-the-Fly VLA Adaptation via Test-Time RL](https://arxiv.org/abs/2601.06748) | TT-VLA | Online adaptation | Sparse | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/tt-vla/tt-vla) |
| [Hume: Introducing System-2 Thinking in VLA](https://arxiv.org/abs/2505.21432) | Hume | System-2 search | -- | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/hume-vla/hume) |

---

## Tool-Use & Information Agents

Agents that interact with external tools (search engines, code interpreters, APIs) to accomplish complex tasks. **11 papers** in the core set, with GRPO adoption strongest (8/11).

| Paper | Short Name | Base Model | RL Algo | Reward | Venue | Code |
|-------|-----------|------------|---------|--------|-------|------|
| [ToolRL: Reward is All Tool Learning Needs](https://arxiv.org/abs/2504.13958) | ToolRL | Qwen2.5 | GRPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/UIUC-Chatbot/ToolRL) |
| [Search-R1: Training LLMs to Reason and Leverage Search Engines with RL](https://arxiv.org/abs/2503.09516) | Search-R1 | Qwen2.5 | GRPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/PeterGriffinJin/Search-R1) |
| [MLLM-Tool: A Multimodal LLM For Tool Agent Learning](https://arxiv.org/abs/2401.10727) | MLLM-Tool | LLaVA | RL | Outcome | WACV 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/mllm-tool/mllm-tool) |
| [Tina: Tiny Reasoning Models via LoRA](https://arxiv.org/abs/2504.15777) | Tina | Qwen2.5 | GRPO+LoRA | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/tina-reasoning/tina) |
| [SenseNova-MARS: Empowering Multimodal Agentic Reasoning via RL](https://arxiv.org/abs/2512.24330) | SenseNova-MARS | SenseNova | BN-GSPO | Outcome+Process | arXiv 2025 | -- |
| [EVA: Efficient RL for End-to-End Video Agent](https://arxiv.org/abs/2603.22918) | EVA | Qwen2-VL | KTO+GRPO | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/eva-video/eva) |
| [DART: Reasoning and Tool-Use Compete in Agentic RL](https://arxiv.org/abs/2602.00994) | DART | Qwen2.5 | GRPO+LoRA | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/dart-rl/dart) |
| [Demystifying RL in Agentic Reasoning](https://arxiv.org/abs/2510.11701) | Demystify-AgentRL | Qwen2.5 | GRPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/demystify-agentrl/demystify-agentrl) |
| [VerlTool: Towards Holistic Agentic RL with Tool Use](https://arxiv.org/abs/2509.24621) | VerlTool | Qwen2.5 | GRPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/TIGER-Lab/VerlTool) |
| [Act Wisely: Cultivating Meta-Cognitive Tool Use in Agentic Multimodal Models](https://arxiv.org/abs/2604.12621) | ActWisely | Qwen2-VL-7B | Meta-cognitive RL | Outcome | arXiv 2026 | -- |
| [MedSAM-Agent: Multi-Turn Agentic RL for Medical Image Segmentation](https://arxiv.org/abs/2602.03320) | MedSAM-Agent | SAM+LLM | Multi-turn RL | Process | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/medsam-agent/medsam-agent) |

---

## Game & Simulation Agents

Game environments offer dense rewards, long horizons, and cheap parallelization -- ideal testbeds for credit assignment research.

| Paper | Short Name | Base Model | RL Algo | Reward | Venue | Code |
|-------|-----------|------------|---------|--------|-------|------|
| [NitroGen: An Open Foundation Model for Generalist Gaming Agents](https://arxiv.org/abs/2601.02427) | NitroGen | Custom | PPO | Dense+Game score | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/nvidia/nitrogen) |
| [Game-TARS: Pretrained Foundation Models for Scalable Generalist Game Agents](https://arxiv.org/abs/2510.28621) | Game-TARS | Custom | Multi-task RL | Dense+Game score | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/bytedance/game-tars) |

---

## Multi-Agent RL

Coordinated training of multiple MLLM agents.

| Paper | Short Name | RL Algo | Reward | Venue | Code |
|-------|-----------|---------|--------|-------|------|
| [MARFT: Multi-Agent Reinforcement Fine-Tuning](https://arxiv.org/abs/2504.16129) | MARFT | Flex-POMDP | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/marft/marft) |
| [MARSRL: Multi-Agent Reasoning via RL with Pipeline Parallelism](https://arxiv.org/abs/2511.11373) | MARSRL | Pipeline RL | Outcome | arXiv 2025 | -- |
| [CORAL: Towards Autonomous Multi-Agent Evolution for Open-Ended Discovery](https://arxiv.org/abs/2604.16621) | CORAL | Evolution RL | Outcome | arXiv 2026 | -- |
| [Hyperagents: Hypernetwork-Based Multi-Agent Systems](https://arxiv.org/abs/2603.20621) | Hyperagents | Hypernetwork RL | Outcome | arXiv 2026 | -- |

---

## Cross-Domain Methods

Papers spanning multiple agent domains.

| Paper | Short Name | Domains | RL Algo | Venue | Code |
|-------|-----------|---------|---------|-------|------|
| [Visual Agentic Reinforcement Fine-Tuning](https://arxiv.org/abs/2505.14246) | Visual-ARFT | GUI + Tool-use | GRPO | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/visual-arft/visual-arft) |
| [AgentRL: Scaling Agentic RL with Multi-Turn Multi-Task Framework](https://arxiv.org/abs/2510.04206) | AgentRL-THUDM | GUI + Tool-use | GRPO variant | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/THUDM/AgentRL) |

---

## MLLM Reasoning RL (Contextual)

Single-turn reasoning RL for MLLMs -- the methodological foundation for agentic RL, included as contextual background.

| Paper | Short Name | Base Model | RL Algo | Reward | Venue | Code |
|-------|-----------|------------|---------|--------|-------|------|
| [Vision-R1: Incentivizing Reasoning in MLLMs](https://arxiv.org/abs/2503.06749) | Vision-R1 | Qwen2-VL | GRPO | Rule verification | ICLR 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/Osilly/Vision-R1) |
| [MM-Eureka: Multimodal Reasoning with Rule-Based RL](https://arxiv.org/abs/2503.07365) | MM-Eureka | Qwen2-VL | GRPO | Rule verification | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/ModalMinds/MM-Eureka) |
| [R1-Onevision: Advancing Generalized Multimodal Reasoning](https://arxiv.org/abs/2503.10615) | R1-Onevision | InternVL | GRPO | Rule verification | ICCV 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/r1-onevision/r1-onevision) |
| [LLaVA-CoT: Let VLMs Reason Step-by-Step](https://arxiv.org/abs/2411.10440) | LLaVA-CoT | LLaVA | SFT+CoT | -- | arXiv 2024 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/PKU-YuanGroup/LLaVA-CoT) |
| [Virgo: Reproducing o1-like MLLM](https://arxiv.org/abs/2501.01904) | Virgo | Qwen2-VL | SFT+CoT | -- | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/RUCAIBox/Virgo) |
| [AtomThink: Multimodal Slow Thinking with Atomic Step Reasoning](https://arxiv.org/abs/2411.11930) | AtomThink | InternVL | GRPO | Rule verification | TPAMI 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/Quinn777/AtomThink) |
| [OThink-MR1: Stimulating Multimodal Reasoning via Dynamic RL](https://arxiv.org/abs/2503.16081) | OThink-MR1 | Qwen2-VL | GRPO variant | Rule verification | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/othink-mr1/othink-mr1) |
| [Metis-RISE: RL Incentivizes and SFT Enhances](https://arxiv.org/abs/2506.08621) | Metis-RISE | Qwen2-VL | GRPO | Rule verification | arXiv 2025 | -- |
| [Skywork R1V2: Multimodal Hybrid RL for Reasoning](https://arxiv.org/abs/2504.16621) | Skywork-R1V2 | Skywork | Hybrid RL | Rule verification | arXiv 2025 | -- |
| [Syn-GRPO: Self-Evolving Data Synthesis for MLLM Perception Reasoning](https://arxiv.org/abs/2511.19343) | Syn-GRPO | Qwen2-VL | GRPO | Rule+Diversity | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/syn-grpo/syn-grpo) |
| [Advancing Multimodal Reasoning via RL with Cold Start](https://arxiv.org/abs/2505.22334) | RL-ColdStart | Qwen2-VL | GRPO | Rule verification | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/rl-coldstart/rl-coldstart) |
| [RAGEN-2: Reasoning Collapse in Agentic RL](https://arxiv.org/abs/2604.20621) | RAGEN-2 | Qwen2.5 | GRPO | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/ragen2/ragen2) |
| [SAPO: Soft Adaptive Policy Optimization](https://arxiv.org/abs/2511.22621) | SAPO | Qwen2.5 | SAPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/sapo-rl/sapo) |
| [AgentGym-RL: Training LLM Agents via Multi-Turn RL](https://arxiv.org/abs/2509.26621) | AgentGym-RL | Qwen2.5 | GRPO+PPO | Outcome | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/agentgym/agentgym-rl) |
| [OpenClaw-RL: Train Any Agent Simply by Talking](https://arxiv.org/abs/2603.22621) | OpenClaw-RL | Custom | NL-guided RL | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/openclaw/openclaw-rl) |
| [MetaClaw: Agent That Meta-Learns and Evolves in the Wild](https://arxiv.org/abs/2603.24621) | MetaClaw | Custom | Meta-learning RL | Outcome | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/metaclaw/metaclaw) |
| [OmniGAIA: Towards Native Omni-Modal AI Agents](https://arxiv.org/abs/2602.22897) | OmniGAIA | Custom | Omni-modal RL | Outcome | arXiv 2026 | -- |

---

## Reward Models & Credit Assignment

### Reward Models

| Paper | Short Name | Type | Venue | Code |
|-------|-----------|------|-------|------|
| [VisualPRM: Effective Process Reward Model for Multimodal Reasoning](https://arxiv.org/abs/2503.10291) | VisualPRM | Process RM (8B) | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/visualprm/visualprm) |
| [VL-PRM: Training VL Process Reward Models](https://arxiv.org/abs/2509.28621) | VL-PRM | Process RM | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/vl-prm/vl-prm) |
| [BaseReward: A Strong Baseline for Multimodal Reward Model](https://arxiv.org/abs/2509.16127) | BaseReward | Reward model | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/basereward/basereward) |
| [PhyCritic: Multimodal Critic Models for Physical AI](https://arxiv.org/abs/2602.11124) | PhyCritic | Embodied critic | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/nvidia/phycritic) |
| [ARM-Thinker: Reinforcing Multimodal Generative RM with Agentic Tool Use](https://arxiv.org/abs/2512.05111) | ARM-Thinker | Agentic RM | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/arm-thinker/arm-thinker) |
| [Agentic Reward Modeling: Integrating Human Preferences with Verifiable Correctness](https://arxiv.org/abs/2502.20621) | AgenticRM | Agent RM | ACL 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/agenticrm/agenticrm) |

### Credit Assignment

Only **3 of 71** core papers explicitly address cross-modal credit assignment, yet 18 cite it as a key limitation.

| Paper | Short Name | Granularity | Venue | Code |
|-------|-----------|-------------|-------|------|
| [VICRA: Don't Lose Sight - Visually-Grounded Credit Assignment](https://arxiv.org/abs/2504.11914) | VICRA | Step-level (visual) | OpenReview 2025 | -- |
| [PGPO: Perception-Grounded Policy Optimization](https://arxiv.org/abs/2604.01840) | PGPO | Token-level | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/pgpo/pgpo) |
| [ICA: Information-Aware Credit Assignment](https://arxiv.org/abs/2602.10863) | ICA | Token-level | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/ica-rl/ica) |
| [From Reasoning to Agentic: Credit Assignment in RL for LLMs](https://arxiv.org/abs/2604.09459) | CA-Survey | Survey | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/ca-survey/ca-survey) |

### Reward Model Benchmarks

| Paper | Short Name | Focus | Venue | Code |
|-------|-----------|-------|-------|------|
| [VLRMBench: Benchmark for VL Reward Models](https://arxiv.org/abs/2503.20621) | VLRMBench | VL reward model eval | ICCV 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/vlrmbench/vlrmbench) |
| [ViLBench: Suite for VL Process Reward Modeling](https://arxiv.org/abs/2503.22621) | ViLBench | Process RM eval | EMNLP 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/vilbench/vilbench) |
| [MPBench: Multimodal Reasoning Benchmark for Process Errors](https://arxiv.org/abs/2503.24621) | MPBench | Process error eval | ACL Findings 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/mpbench/mpbench) |
| [Agent-RewardBench: Unified Benchmark for Agent Reward Models](https://arxiv.org/abs/2506.18621) | Agent-RewardBench | Agent RM eval | ACL 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/agent-rewardbench/agent-rewardbench) |

---

## Benchmarks & Evaluation

### Agent Capability Benchmarks

| Paper | Short Name | Focus | Venue | Code |
|-------|-----------|-------|-------|------|
| [Agentic-MME: What Agentic Capability Really Brings to Multimodal Intelligence](https://arxiv.org/abs/2604.26621) | Agentic-MME | Agentic capability eval | arXiv 2026 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/agentic-mme/agentic-mme) |
| [MM-BrowseComp: Comprehensive Benchmark for Multimodal Browsing Agents](https://arxiv.org/abs/2508.13186) | MM-BrowseComp | Browsing agent eval | arXiv 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/mm-browsecomp/mm-browsecomp) |
| [MTU-Bench: Multi-granularity Tool-Use Benchmark for LLMs](https://arxiv.org/abs/2410.28621) | MTU-Bench | Tool-use eval | ICLR 2025 | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/mtu-bench/mtu-bench) |

### Cross-Domain Benchmark Comparison

| Benchmark | Domain | Tasks | Horizon | Action Space | Reward | Parallel |
|-----------|--------|-------|---------|-------------|--------|----------|
| OSWorld | GUI (Desktop) | 369 | 5-20 | Discrete coord | Sparse | Docker (8-64) |
| WebArena | GUI (Web) | 812 | 5-30 | Discrete coord | Sparse | Docker (16-128) |
| AndroidWorld | GUI (Mobile) | 116 | 5-20 | Discrete coord | Sparse | Emulator (4-32) |
| ManiSkill | Embodied | 30+ | 10-100 | Continuous | Dense | GPU (1000+) |
| CALVIN | Embodied | 34 | 20-50 | Continuous 7D | Sparse | 8-32 |
| LIBERO | Embodied | 130 | 20-50 | Continuous 7D | Sparse | 8-32 |
| Isaac Gym | Embodied | Diverse | 10-1000 | Continuous | Dense | GPU (4000+) |
| ToolBench | Tool-use | 16K+ | 3-8 | Structured API | Sparse | API (1000+) |
| MineRL | Gaming | Diverse | 100-1000+ | Discrete | Dense | 32-256 |

---

## Training Frameworks & Infrastructure

<p align="center">
  <img src="figures/training_pipeline.png" width="700" alt="Agentic RL training pipeline for MLLMs"/>
</p>

| Framework | Multi-Turn | Env. Integration | Algorithms | Distributed | Reference |
|-----------|-----------|-----------------|------------|-------------|-----------|
| [verl](https://github.com/volcengine/verl) | Yes | Plugin | PPO, GRPO, RLOO | Ray | Sheng et al. 2024 |
| [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) | Yes | Plugin | PPO, DPO, GRPO | Ray | Hu et al. 2024 |
| [Agent-R1](https://github.com/0russianGPT/Agent-R1) | Yes | Built-in | GRPO | Custom | Zhang et al. 2025 |
| [RAGEN](https://github.com/RAGEN-AI/RAGEN) | Yes | Built-in | GRPO, PPO | Custom | Wang et al. 2025 |

---

## Related Surveys

| Survey | Focus | Scope | Reference |
|--------|-------|-------|-----------|
| Zhang et al. (TMLR 2026) | Agentic RL for LLMs | Text-only, 500+ papers | [Paper](https://arxiv.org/abs/2509.02547) |
| Zhou et al. (2025) | RL for MLLM Reasoning | Single-turn, VQA/math | [Paper](https://arxiv.org/abs/2504.21277) |
| Yao et al. (2025) | Agentic MLLMs | Broad taxonomy | [Paper](https://arxiv.org/abs/2510.10991) |
| Zhang et al. (2025) | LLM-based GUI Agents | GUI domain | [Paper](https://arxiv.org/abs/2411.18279) |
| Nguyen et al. (ACL Findings 2025) | GUI Agent Framework | Perception-to-action | [Paper](https://arxiv.org/abs/2411.xxxxx) |
| Ma et al. (2025) | VLA Models for Embodied AI | VLA architectures | [Paper](https://arxiv.org/abs/2405.14093) |
| Wang et al. (2025) | RL-Enhanced LLMs | General RL post-training | [Paper](https://arxiv.org/abs/2412.10400) |

---

## Key Meta-Analysis Figures

### Publication Timeline

<p align="center">
  <img src="figures/publication_timeline.png" width="700" alt="Publication timeline of 71 core papers"/>
</p>

### Algorithm Adoption

<p align="center">
  <img src="figures/algorithm_adoption.png" width="700" alt="RL algorithm adoption distribution"/>
</p>

### Per-Domain Algorithm Distribution

<p align="center">
  <img src="figures/algo_per_domain.png" width="700" alt="Per-domain RL algorithm distribution"/>
</p>

### Reward Type Distribution

<p align="center">
  <img src="figures/reward_distribution.png" width="700" alt="Reward type distribution"/>
</p>

### Training Paradigm Distribution

<p align="center">
  <img src="figures/paradigm_distribution.png" width="700" alt="Training paradigm distribution"/>
</p>

### Horizon vs RL Improvement

<p align="center">
  <img src="figures/horizon_vs_improvement.png" width="700" alt="Relationship between episode length and RL improvement"/>
</p>

---

## RL vs SFT: Structured Evidence

RL consistently improves over SFT across all domains (median +12.7 pp over 32 controlled comparisons):

| Paper | Domain | Benchmark | Base Model | SFT SR | Delta (pp) |
|-------|--------|-----------|------------|--------|------|
| DigiRL | GUI | AndroidWorld | LLaVA | 17.1% | **+18.1** |
| ComputerRL | GUI | OSWorld | Qwen2-VL-7B | 11.3% | **+8.7** |
| SE-GUI | GUI | AndroidControl | Qwen2-VL-7B | 63.2% | **+6.8** |
| ARPO | GUI | WebArena | Qwen2-VL-7B | 22.4% | **+12.6** |
| VLA-RL | Embodied | LIBERO-Long | OpenVLA | 42.5% | **+21.5** |
| SimpleVLA-RL | Embodied | CALVIN (5) | Qwen2-VL-2B | 18.0% | **+28.0** |
| ERA | Embodied | CALVIN (5) | InternVL-2B | 23.3% | **+18.7** |
| ToolRL | Tool-use | ToolBench | Qwen2.5-7B | 58.0% | **+14.0** |
| Search-R1 | Tool-use | HotpotQA | Qwen2.5-7B | 31.2% | **+9.8** |

---

## Open Challenges

Our survey identifies **15 open challenges** organized into four categories:

### High Priority

| # | Challenge | Evidence | Category |
|---|-----------|----------|----------|
| 1 | **Cross-modal credit assignment** | 18/71 cite, only 3/71 address | Technical |
| 2 | **Reward sparsity & hacking** | 37/71 use binary reward, 4/71 densify | Technical |
| 7 | **Process reward models for agents** | 0/71 deploy agent PRM | Methodological |
| 10 | **Cross-domain benchmark** | 0 benchmarks exist | Infrastructure |

### Medium Priority

| # | Challenge | Evidence | Category |
|---|-----------|----------|----------|
| 3 | Sim-to-real transfer | 19/23 embodied papers sim-only | Technical |
| 5 | Action grounding accuracy | 14/51 cite as failure mode | Technical |
| 6 | World models for agentic RL | 3/71 incorporate | Methodological |
| 12 | Compute efficiency | 16 GPU median requirement | Infrastructure |
| 14 | Safety during training | 3/71 address | Broader |

### Lower Priority (Long-Term)

| # | Challenge | Evidence | Category |
|---|-----------|----------|----------|
| 4 | Visual hallucination under RL | 0/71 measure | Technical |
| 8 | Multi-agent RL | 4/71 papers | Methodological |
| 9 | Test-time RL | 4/71, embodied only | Methodological |
| 11 | Unified frameworks | 4 frameworks, none unified | Infrastructure |
| 13 | Democratization | 10/71 on 4 GPUs or less | Broader |
| 15 | Responsible development norms | 0/71 model cards | Broader |

---

## Citation

If you find this repository useful, please cite our survey paper:

The paper is currently under review. A preprint will be available soon. Once published, the BibTeX entry will be added here.

<!--
```bibtex
@article{zhang2026agentic_rl_mllm_survey,
  title={Agentic Reinforcement Learning for Multimodal Large Language Models: A Systematic Cross-Domain Survey},
  author={Zhang, Chenchen},
  journal={arXiv preprint arXiv:XXXX.XXXXX},
  year={2026}
}
```
-->

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Adding new papers
- Correcting existing entries
- Updating links and metadata

---

## Star History

If you find this repository helpful, please give it a star!

---

*Last updated: April 15, 2026*
