# AGENTS.md — GPF-301 新会话接着上课的说明书

这门课（`GPF-301`：从赌徒心理、脑科学到金融圈，全 16 讲）的所有进度、大纲、讲义、配图和复习记录都存在本地文件里，换了新窗口也能直接无缝接上。

## 1. 新窗口冷启动先看这 4 个文件
1. [STATE.json](STATE.json)：看现在讲到哪一讲、有没有正在拆的支线原著、有没有留着没答的疑问。
2. [docs/SYLLABUS.md](docs/SYLLABUS.md)：看这一讲要解开什么困惑、读哪些真实论文和书。
3. [docs/PEDAGOGY_STANDARD.md](docs/PEDAGOGY_STANDARD.md)：守住说人话底线，严禁 AI 汇报腔和财经营销号腔。
4. [MASTER_COURSEBOOK.md](MASTER_COURSEBOOK.md)：看前面已经讲过哪些原著和真实案例，避免重复。

## 2. 怎么讲好每一讲（把功夫下在后台，端上来要好读）
1. **先查再写**：论文作者、年份、样本量先核实，涉及赔率、凯利仓位和费率磨损先用 Python 算准，绝不凭印象瞎编。
2. **双独立 Agent 盲审过关才交付**：初稿落盘后，不自己审自己，按 [`deep-seminar-skill/references/multi-agent-review-gate.md`](../deep-seminar-skill/references/multi-agent-review-gate.md) 并行派发 2 个隔离审核 Agent（① 零背景试读官：抓卡壳段 + 做闭卷 3 句复述；② 冷血人话主编：跑 `slop_scorer.py --min-score 85 --reader-mode` 专杀“不是 X 而是 Y”、怪比喻和夸张词）。两审全通过才正式端给学生。
3. **每讲结构**：开头 3 句大白话亮底牌 → 10 秒小直觉题 → 最小对比例子 → 旧解释卡在哪 → 先说清机制再挂术语 + 赌场和金融对照 + 诚实说明类比在哪失效 → 小数字手算与真实案例 → 这套理论解释不了什么 → 文末 3 条 `看到 X → 本质是 Y → 立刻做 Z` 行动小抄 + 2 道思考题。
4. **图文配合**：静态图卡做 2x 高清 PNG 原位插在对应段落下方（先看预览确认不压字）；适合动手试的规律在顶部放 1 个真互动沙盒。
5. **随时停下来拆书 & 自动合订**：如果学生对提到的某本书特别感兴趣，随时压入 `branch_stack` 加开 `lecture_XXb_<book>.md` 把书拆透再回主课表；每讲完一次同步更新 `STATE.json` 和 `MASTER_COURSEBOOK.md`。
