# Hi, I'm Dekun (Gloria) Sun 👋

**English** · [中文](README.zh-CN.md)

**I take open questions in AI for science from scoping to a decision.** I evaluate LLMs and agents in scientific workflows. Success and exit criteria are set before each run, and each project ends in a decision: what to fund, what to stop, and what would change the answer.

**Now**

🔬 Founder and chief editor of [ai4s.fyi](https://ai4s.fyi), a source-linked map of AI for Science: people, research, companies and capital

🎤 LiveLab: oral presentation at AIAS+ 2026, San Francisco ([post](https://www.linkedin.com/feed/update/urn:li:activity:7525636896597663745/)) · BioEvidenceBench: poster at Deep Matters 2026, Imperial College London ([post](https://www.linkedin.com/feed/update/urn:li:activity:7532092064784887808/))

🎓 Master's in computer science, University of Pennsylvania (in progress)

**Previously**

💼 **Management consulting** → **10 years as a founding member building a shopping advisory website from zero to one** (strategy to partnerships to product) → **User Product & Growth at TikTok Shop**

↳ The shopping site: tens of millions of social media followers, over a million monthly active users, over a billion dollars a year in revenue generated for publishers. No. 1 affiliate for major US department stores and retailers and a top-5 affiliate traffic source for Amazon; later expanded to Europe and Australia.

🎓 Master's in materials science, University of Pennsylvania

🔗 [LinkedIn](https://www.linkedin.com/in/gloriasun/)

---

## 🆕 New: BioEvidenceBench

Where do AI agents lose evidence when they turn historical scientific literature into data? The same pages are read as legacy OCR, modern OCR and expert transcription, with the plan pre-registered and frozen before the test pages ran.

- Modern OCR moved extraction value F1 from 0.60 / 0.64 to 0.95 / 0.98 on the two books.
- After that, the loss moved to name linking: a plain GBIF lookup failed on 14 of 34 correctly extracted bird names.
- For the next unit of spend: check whether the input text has already lost the values before paying for a larger extraction model.

📜 [**BioEvidenceBench**](https://github.com/dekunsun/BioEvidenceBench) · [Decision memo](https://github.com/dekunsun/BioEvidenceBench/blob/main/docs/product.md) · [Lessons learned](https://github.com/dekunsun/BioEvidenceBench/blob/main/docs/lessons_learned.md) · [Preprint](https://dekunsun.github.io/BioEvidenceBench/docs/preprint/preprint.html) (in progress, not peer reviewed)

---

## 🧪 Agents in scientific workflows

Where can an agent's output be trusted, and where should a person take over?

🔥 [**LiveLab**](https://github.com/dekunsun/livelab) - Can an AI watching a lab run tell when its evidence cannot support a verdict? With nothing stated, each of four models gave a verdict on all 30 items where only "cannot verify" was right. Stating the sensor gap and the scoring rules brought missed escalations and missed faults to 0 of 30 for Claude Opus 5.5, Gemini 3.1 Pro and GPT-6 Astra on the public set (one run each; the launch gate still needs three runs and a held-out set). The product design follows from this: the system owns the verified status, and the model explains. [Preprint](https://dekunsun.github.io/livelab/docs/preprint/preprint.html) · [Results](https://dekunsun.github.io/livelab/docs/leaderboard.html)

⏱️ [**LiveLab 2.0**](https://github.com/dekunsun/livelab2) - Can an agent with a look-back tool and a data budget find when an anomaly began? The primary prediction, that it beats a fixed recent window, was not shown; it did locate more onsets than a classical change detector (17 vs 8 of 25).

📜 [**BioEvidenceBench**](https://github.com/dekunsun/BioEvidenceBench) - Extraction, evidence grounding and name linking on historical biodiversity literature (above).

🤖 [**AI-to-Lab Orchestrator**](https://github.com/dekunsun/ai-to-lab-orchestrator) - A self-driving-lab prototype: an optimizer's next-experiment suggestion becomes a workflow that passes a safety gate before it runs. Documents six real defects found along the way, five of them silent.

---

## ⚗️ From research evidence to resource decisions

Reproduce the public evidence, find where it stops holding, then decide what to fund.

📊 [**Materials Intelligence**](https://github.com/dekunsun/materials-intelligence) - A market-led strategy for AI materials discovery (solid-state batteries, chip cooling, crystal stability). Re-scores 73 public stability models, adds buyer-side evidence gates, and ends in [11 investment decisions](https://github.com/dekunsun/materials-intelligence/blob/main/data/board/decisions.csv) with continue and stop conditions. At a 1% validation budget, 48 of the 73 picked structures at least 95% DFT-stable (random: 15.5%).

🧾 [**SpecLab**](https://github.com/dekunsun/SpecLab) - Turns a customer's property spec into a graded candidate list: 93,902 database entries become 20 oxides, each with its evidence stated. Of 59 registered predictions, 31 held, 24 failed and 4 could not be read.

---

## 🛡️ Live governance for a global short-video platform

🧭 [**Live Governance Agent**](https://github.com/dekunsun/live-governance-agent) - A read-only assistant that attributes anomalies in live-streaming policy operations; it returns evidence and a person makes the call. A fine-tuned 4B open model reached 94–96% attribution accuracy against 79–81% for a frontier model without training. The [PRD](https://github.com/dekunsun/live-governance-agent/blob/main/docs/PRD.en.md) ends with three rollout options. All data is synthetic.
