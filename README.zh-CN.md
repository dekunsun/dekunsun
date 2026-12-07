# 你好，我是孙德坤（Gloria）👋

**我把 AI for Science 里的开放问题从立项带到决定。** 我评测科学工作流里的大模型和智能体，也对小的开源模型做后训练，检验评测指出的方向。成功标准和退出条件在每次运行前定好，每个项目以一个决定收尾：投什么、停什么、什么证据会改变这个答案。

**现在**

- 🔬 在做 [ai4s.fyi](https://ai4s.fyi)：一张 AI for Science 的地图，覆盖人物、研究、公司和资本，每一条都有出处，由多智能体综述管线生成
- 🎤 LiveLab：AIAS+ 2026（旧金山）口头报告（[帖子](https://www.linkedin.com/feed/update/urn:li:activity:7525636896597663745/)）· BioEvidenceBench：Deep Matters 2026（伦敦帝国理工学院）海报（[帖子](https://www.linkedin.com/feed/update/urn:li:activity:7532092064784887808/)）
- 🎓 宾夕法尼亚大学计算机科学应用科学硕士（MAS-CS）在读

**此前**

- 💼 生物医药管理咨询（IQVIA）→ 作为创始成员，用 10 年把一家消费者购物创业公司从 0 到 1 做起来 → TikTok 用户产品
- 🎓 宾夕法尼亚大学材料科学与工程硕士

🔗 [LinkedIn](https://www.linkedin.com/in/gloriasun/) · [ai4s.fyi](https://ai4s.fyi)

---

## 🆕 新项目：BioEvidenceBench

AI 把历史科学文献变成数据时，证据是在哪一步丢的？这个基准与加州科学院的研究者合作完成：同一批书页分别用旧 OCR、新 OCR 和专家转写来读，方案在测试页运行之前预注册并冻结。

- 换成新 OCR 后，两本书的抽取 value F1 从 0.60 / 0.64 升到 0.95 / 0.98。
- 之后损失转移到名称链接：34 个抽取正确的鸟类学名里，直接查 GBIF 有 14 个没有链接成功。
- 在 OCR 文本修复上，GRPO 走了奖励的捷径，学会照抄输入；SFT 则把受损词的修复率从 4% 提到 40%（测试行来自训练用的几本书，训练时未见过）。
- 对下一份投入的含义：在为更大的抽取模型付费之前，先检查上游的文本损失和分类名称链接。

📜 [**BioEvidenceBench**](https://github.com/dekunsun/BioEvidenceBench) · [决策备忘录](https://github.com/dekunsun/BioEvidenceBench/blob/main/docs/product.md) · [经验总结](https://github.com/dekunsun/BioEvidenceBench/blob/main/docs/lessons_learned.md) · [预印本](https://dekunsun.github.io/BioEvidenceBench/docs/preprint/preprint.html)（撰写中，未经同行评审）

---

## 🧪 科学工作流里的智能体

智能体的输出在哪里可以信，在哪里应该交给人？

🔥 [**LiveLab**](https://github.com/dekunsun/livelab) - AI 监看一次实验时，能不能判断手里的证据不足以下结论？在 68 次蒸馏运行上模拟故障，不给任何提示时，传感器不足以支持结论的 2,134 次判断里，模型有 2,127 次（99.7%）仍然下了结论。提醒传感器有缺口后，30 道观测不到的题上不再有错误结论，代价是 30 个看得见的故障漏掉了 7–18 个。再写明评分规则，Claude Opus 5.5、Gemini 3.1 Pro 和 GPT-6 Astra 在公开集上的漏升级和漏报故障都是 30 题中 0 题（各跑一次；上线门槛还需要三次运行和留出集）。系统设计由此而来：确定性代码负责“已核实”这个状态，模型负责解释。[预印本](https://dekunsun.github.io/livelab/docs/preprint/preprint.html) · [结果](https://dekunsun.github.io/livelab/docs/leaderboard.html)

⏱️ [**LiveLab 2.0**](https://github.com/dekunsun/livelab2) - 带一个回看工具和一份数据预算的智能体，能不能找到异常从什么时候开始？主要预测（它优于固定的最近窗口）没有得到支持；它定位到的起点比经典变点检测多（25 个里 17 对 8）。

📜 [**BioEvidenceBench**](https://github.com/dekunsun/BioEvidenceBench) - 历史生物多样性文献上的抽取、证据定位、名称链接和 OCR 修复（见上）。

🤖 [**AI-to-Lab Orchestrator**](https://github.com/dekunsun/ai-to-lab-orchestrator) - 自驱动实验室原型：优化器给出的下一个实验建议变成工作流，先过安全关卡再运行。记录了过程中发现的六个真实缺陷，其中五个是静默的。

---

## ⚗️ 从研究证据到资源决策

复现公开证据，找到结论不再成立的地方，再决定投什么。

📊 [**Materials Intelligence**](https://github.com/dekunsun/materials-intelligence) - 基于公开信息、从外部视角做的 AI 材料发现策略（固态电池、芯片散热、晶体稳定性）。在 Matbench Discovery 上重新计分 73 个稳定性模型和 62 个热导率模型，在 499 个实测电解质上回测六种选择策略，跑了一个预注册的 CSP 重训对照，再加上买家侧的证据关卡，最后落到 [11 项研发决定](https://github.com/dekunsun/materials-intelligence/blob/main/data/board/decisions.csv)，各有继续条件和停止条件（芯片散热转为“观察”）。

🧾 [**SpecLab**](https://github.com/dekunsun/SpecLab) - 把客户的性能指标变成分级的候选清单：93,902 条数据库记录筛到 20 个氧化物，每个都写明证据。59 条预注册的预测里，31 条成立，24 条不成立，4 条无法判读。

---

## 🎛️ 后训练与奖励设计

真正改变模型行为的是什么：交互层（harness）、示范，还是奖励？

📜 [**BioEvidenceBench：训练研究**](https://github.com/dekunsun/BioEvidenceBench) - 用图书馆的真实 OCR 文本，以专家转写为标准答案：0.6B 的小模型能不能学会上面说的修复？SFT 教会了它，在一本留出的法语书上还保住了大约一半的提升。GRPO 学会了把输入原样交回，因为奖励从不惩罚照抄；奖励审计找出五个漏洞，其中两个是人工复核才发现的。[RL 技术报告](https://dekunsun.github.io/BioEvidenceBench/docs/rl_report/rl_report.html)

🧭 [**Live Governance Agent**](https://github.com/dekunsun/live-governance-agent) - 训练一个小的开源模型去查直播平台上的指标异常，比如处罚量或申诉量为什么突然上涨。它用只读工具收集证据，结论由人下。同一个确定性的 8 项评分器既是评测，也是 RL 奖励。修好交互层后，失败从工具调用转到了判断；给一个稀有类别补示范，这一类从 11 题对 0 题变成 11 题全对；8B 只比 4B 多对 4 题；GRPO 在三个随机种子上只多对 +4 / +1 / 0 题。[后训练报告](https://github.com/dekunsun/live-governance-agent/blob/main/reports/posttrain_report.md)。[PRD](https://github.com/dekunsun/live-governance-agent/blob/main/docs/PRD.md) 以三个上线方案收尾。全部数据为合成数据。

---

[English version](README.md)
