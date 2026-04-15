# Contributing to Awesome Agentic RL for Multimodal LLMs

Thank you for your interest in contributing to this repository! This curated list aims to be a comprehensive and up-to-date resource for the agentic RL for MLLM community.

## How to Contribute

### Adding a New Paper

1. **Fork** this repository
2. **Add the paper** to the appropriate section in `README.md`
3. **Add the paper** to `paper_database.csv` with all required fields
4. **Submit a Pull Request** with a clear description

#### Paper Entry Format (README.md)

```markdown
| [Paper Title](https://arxiv.org/abs/XXXX.XXXXX) | ShortName | Base Model | RL Algo | Reward Type | Venue Year | [![Code](https://img.shields.io/badge/Code-GitHub-blue)](https://github.com/xxx/xxx) |
```

- Use the full paper title
- Link to the arXiv page (preferred) or official venue page
- Use `--` if code is not available
- Place the paper in the most relevant section based on its primary domain

#### Paper Database Entry (paper_database.csv)

Each paper should have the following 14 fields:

| Field | Description | Example |
|-------|-------------|---------|
| `id` | Sequential ID | 106 |
| `title` | Full paper title | "My New Paper: RL for GUI Agents" |
| `short_name` | Abbreviated name | MyPaper |
| `domain` | Primary domain | gui / embodied / tool_use / gaming / multi_agent / reasoning / reward_model / credit_assignment / benchmark / gui+tool_use (cross-domain) |
| `training_paradigm` | Training approach | r1_style / online / offline / multi_turn / hybrid / test_time / reward_model / benchmark |
| `rl_algorithm` | RL algorithm used | GRPO / PPO / DPO / etc. or N/A |
| `reward_type` | Reward signal type | outcome / dense / process / learned / preference / N/A |
| `venue` | Publication venue | arXiv / NeurIPS 2025 / ICLR 2026 / etc. |
| `year` | Publication year | 2025 |
| `month` | Publication month | 6 |
| `base_model` | Base MLLM used | Qwen2-VL / InternVL / LLaVA / custom_VLA / N/A |
| `action_space` | Action space type | discrete_coord / continuous_7d / structured_api / text / N/A |
| `avg_horizon` | Average episode length | 5-20 / 10-50 / N/A |
| `open_source` | Code availability | yes / no |

### Correcting Existing Entries

If you find an error in an existing entry (wrong link, incorrect venue, outdated code link):

1. Open an **Issue** describing the error
2. Or submit a **Pull Request** with the correction

### Updating Links

- If a paper's code has been released, please submit a PR to add the code link
- If a preprint has been accepted to a venue, please update the venue field

## Inclusion Criteria

Papers should meet the following criteria to be included:

1. **Relevance**: The paper must be at the intersection of at least two of:
   - Multimodal large language models (vision + language)
   - Agentic tasks (multi-step environment interaction)
   - Reinforcement learning (policy optimization from reward signals)

2. **Scope**: The paper should involve either:
   - **Core**: Training MLLM agents with RL (GUI, embodied, tool-use, game, multi-agent)
   - **Contextual**: Supporting methodology (reward models, credit assignment, reasoning RL, benchmarks, training frameworks)

3. **Availability**: The paper should be publicly accessible (arXiv, conference proceedings, etc.)

## Quality Standards

- Ensure all links are working before submitting
- Follow the existing formatting conventions
- Keep descriptions concise and factual
- Do not add promotional or biased language

## Code of Conduct

- Be respectful and constructive in all interactions
- Give proper attribution to paper authors
- Report issues rather than making assumptions about errors

## Questions?

If you have questions about whether a paper should be included or which section it belongs to, please open an Issue for discussion.

Thank you for helping maintain this resource!
