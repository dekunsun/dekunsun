# Hi, I'm Dekun (Gloria) Sun 👋

**I take open questions in AI for science from scoping to a decision.** I evaluate LLMs and agents in scientific workflows, and post-train small open models to test what the evaluations point to. Success and exit criteria are set before each run, and each project ends in a decision: what to fund, what to stop, and what would change the answer.

**Now**

- 🔬 Building [ai4s.fyi](https://ai4s.fyi), a source-linked map of AI for Science (people, research, companies, and capital) powered by a multi-agent synthesis pipeline
- 🎤 LiveLab: oral presentation at AIAS+ 2026, San Francisco ([post](https://www.linkedin.com/feed/update/urn:li:activity:7525636896597663745/)) · BioEvidenceBench: poster at Deep Matters 2026, Imperial College London ([post](https://www.linkedin.com/feed/update/urn:li:activity:7532092064784887808/))
- 🎓 Master of Applied Science in Computer Science, University of Pennsylvania (in progress)

**Previously**

- 💼 Biopharma management consulting (IQVIA) → 10 years as a founding member building a consumer shopping startup from 0 to 1 → User Product at TikTok
- 🎓 M.S. in Materials Science & Engineering, University of Pennsylvania

🔗 [LinkedIn](https://www.linkedin.com/in/gloriasun/) · [ai4s.fyi](https://ai4s.fyi)

---

## 🆕 New: BioEvidenceBench

Where do AI agents lose evidence when they turn historical scientific literature into data? Built in collaboration with researchers at the California Academy of Sciences, the benchmark reads the same pages as legacy OCR, modern OCR, and expert transcription, with the plan pre-registered and frozen before test pages ran.

- Modern OCR moved extraction value F1 from 0.60 / 0.64 to 0.95 / 0.98 on the two books.
- After that, the loss moved to name linking: a plain GBIF lookup failed on 14 of 34 correctly extracted bird names.
- On OCR text repair, GRPO failed through a reward shortcut that favored copying the input, while SFT lifted damaged-word repair from 4% to 40% on held-out lines from the training books.
- For the next unit of spend: check upstream text loss and taxonomic linking before paying for a larger extraction model.

📜 [**BioEvidenceBench**](https://github.com/dekunsun/BioEvidenceBench) · [Decision memo](https://github.com/dekunsun/BioEvidenceBench/blob/main/docs/product.md) · [Lessons learned](https://github.com/dekunsun/BioEvidenceBench/blob/main/docs/lessons_learned.md) · [Preprint](https://dekunsun.github.io/BioEvidenceBench/docs/preprint/preprint.html) (in progress, not peer reviewed)

---

## 🧪 Agents in scientific workflows

Where can an agent's output be trusted, and where should a person take over?

🔥 [**LiveLab**](https://github.com/dekunsun/livelab) - Can an AI watching a lab run tell when its evidence cannot support a verdict? Across simulated faults on 68 distillation runs, unprompted models gave a verdict in 99.7% (2,127 of 2,134) of cases the sensors could not support. Warning about missing sensors removed false verdicts on all 30 unobservable items, at the cost of missing 7–18 of 30 visible faults. Adding explicit scoring rules brought missed escalations and missed faults to 0 of 30 for Claude Opus 5.5, Gemini 3.1 Pro, and GPT-6 Astra on the public set (one run each; the launch gate still needs three runs and a held-out set). The system design follows from this: deterministic code owns the verified status, and the model explains. [Preprint](https://dekunsun.github.io/livelab/docs/preprint/preprint.html) · [Results](https://dekunsun.github.io/livelab/docs/leaderboard.html)

⏱️ [**LiveLab 2.0**](https://github.com/dekunsun/livelab2) - Can an agent with a look-back tool and a data budget find when an anomaly began? The primary prediction, that it beats a fixed recent window, was not shown; it did locate more onsets than a classical change detector (17 vs 8 of 25).

📜 [**BioEvidenceBench**](https://github.com/dekunsun/BioEvidenceBench) - Extraction, evidence grounding, name linking, and OCR repair on historical biodiversity literature (above).

🤖 [**AI-to-Lab Orchestrator**](https://github.com/dekunsun/ai-to-lab-orchestrator) - A self-driving-lab prototype: an optimizer's next-experiment suggestion becomes a workflow that passes a safety gate before it runs. Documents six real defects found along the way, five of them silent.

---

## ⚗️ From research evidence to resource decisions

Reproduce the public evidence, find where it stops holding, then decide what to fund.

📊 [**Materials Intelligence**](https://github.com/dekunsun/materials-intelligence) - An outside-in strategy for AI materials discovery (solid-state batteries, chip cooling, crystal stability). Re-scores 73 stability and 62 thermal-conductivity models on Matbench Discovery, backtests six selection policies on 499 measured electrolytes, runs a pre-registered CSP retraining control, and adds buyer-side evidence gates to reach [11 R&D decisions](https://github.com/dekunsun/materials-intelligence/blob/main/data/board/decisions.csv) with continue and stop conditions (moving chip cooling to "watch").

🧾 [**SpecLab**](https://github.com/dekunsun/SpecLab) - Turns a customer's property spec into a graded candidate list: 93,902 database entries become 20 oxides, each with its evidence stated. Of 59 registered predictions, 31 held, 24 failed, and 4 could not be read.

---

## 🎛️ Post-training and reward design

What actually changes a model's behavior: the harness, the demonstrations, or the reward?

📜 [**BioEvidenceBench: training study**](https://github.com/dekunsun/BioEvidenceBench) - On real library OCR, scored against expert transcriptions: can a 0.6B model learn the repair described above? SFT taught it and kept about half its gain on a held-out French book. GRPO learned to return the input unchanged, because the reward never penalized copying; an audit found five holes in the reward, two of them only through manual review. [RL technical report](https://dekunsun.github.io/BioEvidenceBench/docs/rl_report/rl_report.html)

🧭 [**Live Governance Agent**](https://github.com/dekunsun/live-governance-agent) - A small open model trained to investigate metric anomalies on a live-streaming platform, such as why penalties or appeals suddenly spiked. It gathers evidence with read-only tools, and a person makes the call. One deterministic 8-check grader is both the eval and the RL reward. Fixing the harness moved failures from tool use to judgment; demonstrations for one rare category took it from 0 of 11 to 11 of 11; 8B added only 4 tasks over 4B; GRPO added +4 / +1 / 0 tasks over three seeds. [Post-training report](https://github.com/dekunsun/live-governance-agent/blob/main/reports/posttrain_report.en.md). The [PRD](https://github.com/dekunsun/live-governance-agent/blob/main/docs/PRD.en.md) ends with three rollout options. All data is synthetic.

---

[中文版](README.zh-CN.md)
