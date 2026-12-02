# 你好，我是孙德坤（Gloria）👋

[English](README.md) · **中文**

**我把 AI for Science 里的开放问题从立项带到决定。** 现在评测科学工作流里的大模型和智能体：成功标准和退出条件在每次运行前定好，每个项目以一个决定收尾，写清楚投什么、停什么、什么证据会改变这个答案。

**现在**

🔬 [ai4s.fyi](https://ai4s.fyi) 创始人兼主编：一张 AI for Science 的地图，覆盖人物、研究、公司和资本，每一条都有出处

🎤 LiveLab：AIAS+ 2026（旧金山）口头报告（[帖子](https://www.linkedin.com/feed/update/urn:li:activity:7525636896597663745/)）· BioEvidenceBench：Deep Matters 2026（伦敦帝国理工学院）海报（[帖子](https://www.linkedin.com/feed/update/urn:li:activity:7532092064784887808/)）

🎓 宾夕法尼亚大学计算机硕士在读

**此前**

💼 **管理咨询** → **作为创始成员，10 年把一个购物导购网站从 0 到 1 做起来**（从战略到合作再到产品）→ **TikTok Shop 用户产品与增长**

↳ 购物导购网站：社交媒体粉丝数千万，月活用户百万级，每年为 publishers 带来十亿美元级收入。美国主要百货公司和零售商的第一大 affiliate，亚马逊前五的 affiliate 流量来源；之后扩展到欧洲和澳大利亚。

🎓 宾夕法尼亚大学材料科学硕士

🔗 [LinkedIn](https://www.linkedin.com/in/gloriasun/)

---

## 🆕 新项目：BioEvidenceBench

AI 把历史科学文献变成数据时，证据是在哪一步丢的？同一批书页分别用旧 OCR、新 OCR 和专家转写来读；方案在测试页运行之前预注册并冻结。

- 换成新 OCR 后，两本书的抽取 value F1 从 0.60 / 0.64 升到 0.95 / 0.98。
- 之后损失转移到名称链接：34 个抽取正确的鸟类学名里，直接查 GBIF 有 14 个没有链接到正确的分类单元。
- 对下一份投入的含义：在为更大的抽取模型付费之前，先检查输入文本是不是已经把值丢了。

📜 [**BioEvidenceBench**](https://github.com/dekunsun/BioEvidenceBench) · [决策备忘录](https://github.com/dekunsun/BioEvidenceBench/blob/main/docs/product.md) · [经验总结](https://github.com/dekunsun/BioEvidenceBench/blob/main/docs/lessons_learned.md) · [预印本](https://dekunsun.github.io/BioEvidenceBench/docs/preprint/preprint.html)（撰写中，未经同行评审）

---

## 🧪 科学工作流里的智能体

智能体的输出在哪里可以信，在哪里应该交给人？

🔥 [**LiveLab**](https://github.com/dekunsun/livelab) - AI 监看一次实验时，能不能判断手里的证据不足以下结论？不给任何提示时，四个模型在 30 道只能回答“无法核实”的题上全部给出了结论。写明传感器缺口和评分规则后，Claude Opus 5.5、Gemini 3.1 Pro 和 GPT-6 Astra 在公开集上的漏升级和漏报故障都是 30 题中 0 题（各跑一次；上线门槛还需要三次运行和留出集）。产品设计由此而来：系统负责“已核实”这个状态，模型负责解释。[预印本](https://dekunsun.github.io/livelab/docs/preprint/preprint.html) · [结果](https://dekunsun.github.io/livelab/docs/leaderboard.html)

⏱️ [**LiveLab 2.0**](https://github.com/dekunsun/livelab2) - 带一个回看工具和一份数据预算的智能体，能不能找到异常从什么时候开始？主要预测（它优于固定的最近窗口）没有得到支持；它定位到的起点比经典变点检测多（25 个里 17 对 8）。

📜 [**BioEvidenceBench**](https://github.com/dekunsun/BioEvidenceBench) - 历史生物多样性文献上的抽取、证据定位和名称链接（见上）。

🤖 [**AI-to-Lab Orchestrator**](https://github.com/dekunsun/ai-to-lab-orchestrator) - 自驱动实验室原型：优化器给出的下一个实验建议变成工作流，先过安全关卡再运行。记录了过程中发现的六个真实缺陷，其中五个是静默的。

---

## ⚗️ 从研究证据到资源决策

复现公开证据，找到结论不再成立的地方，再决定投什么。

📊 [**Materials Intelligence**](https://github.com/dekunsun/materials-intelligence) - 由市场出发的 AI 材料发现策略（固态电池、芯片散热、晶体稳定性）。重新计分 73 个公开的稳定性模型，加上买家侧的证据关卡，最后落到 [11 项投入决定](https://github.com/dekunsun/materials-intelligence/blob/main/data/board/decisions.csv)，各有继续条件和停止条件。在 1% 验证预算下，73 个模型里有 48 个挑出的结构至少 95% 是 DFT 稳定的（随机为 15.5%）。

🧾 [**SpecLab**](https://github.com/dekunsun/SpecLab) - 把客户的性能指标变成分级的候选清单：93,902 条数据库记录筛到 20 个氧化物，每个都写明证据。59 条预注册的预测里，31 条成立，24 条不成立，4 条无法判读。

---

## 🛡️ 全球短视频平台的直播治理

🧭 [**Live Governance Agent**](https://github.com/dekunsun/live-governance-agent) - 只读的治理助手，为直播策略运营里的异常做归因；助手给证据，结论由人下。微调后的 4B 开源模型归因准确率 94%–96%，不经训练的前沿模型为 79%–81%。[PRD](https://github.com/dekunsun/live-governance-agent/blob/main/docs/PRD.md) 以三个上线方案收尾。全部数据为合成数据。
