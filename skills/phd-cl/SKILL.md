---
name: phd-cl
description: 起草、改写或 review 学术 PhD/postdoc 的 Cover Letter。基于 intel.md 按 5 Block 结构生成，Block 3 「问题溢出」段是核心。用法：/phd-cl intel.md=<path> position=<school_project>
---

# Cover Letter Skill

为 PhD/postdoc 申请生成一封 1 页、有证据支撑的学术 Cover Letter，读起来像研究轨迹的自然延伸，不是职业转向。

## CONFIG

```text
DOC_HOME       = ~/.phd-doc-flow
METHODOLOGY    = $DOC_HOME/docs/cl_methodology.md           # CL 完整方法论
INTEL_METHOD   = $DOC_HOME/docs/intel_methodology.md        # Phase 0 情报补全方法
CONSISTENCY    = $DOC_HOME/docs/cl_cv_consistency.md        # CL-CV 闭环规则
INTEL_TPL      = $DOC_HOME/templates/intel_template.md      # intel.md A-E 模板
CL_TEMPLATE    = $DOC_HOME/templates/cover_letter_template.tex  # CL LaTeX 默认骨架
NOTES_TPL      = $DOC_HOME/templates/cl_notes_template.md   # 输出 notes 模板
```

如果 `~/.phd-doc-flow/docs/` 不存在，提示用户先按 QUICKSTART 配 `~/.phd-doc-flow/` 目录（cp 仓库 docs/ + templates/）。

## 核心定位

读完信，PI / 评审委员会应该觉得：

> "这位申请人已经在做相关方向。这个 PhD 不是新方向——是收敛与深入。他风险低、可塑性强、入职就能贡献。"

三个特质同时呈现：

- **Research continuity**——PhD 延伸已有工作
- **Plasticity**——对 PI 的方向开放
- **Contribution clarity**——能说清第一年要做什么

这是**求职信，不是学术散文**。每句必须回答：「这对项目意味着什么？」

完整方法论读 `$METHODOLOGY`。

## Inputs

### intel.md（A-E 完整结构）

读取路径由用户提供（参数 `intel.md=<path>`）。结构详见 `$INTEL_TPL`：

- A. Job Ad Analysis
- B. Project & PI Investigation (B1 项目 + B2 PI)
- **C. Strength-Requirement Mapping (Priority + X→Y→Z)** ← Block 4 弹药
- D. Strategic Notes (PI vocabulary, Block 重点分配)
- E. Material Requirements

关键映射规则：

- **Block 2 + Block 4 必须覆盖所有 Critical 项**
- Nice-to-have 最多 1 句
- 只有 X→Y→Z 链条完整的 entry 才进信件

### 三种入口（Phase 0 自动判断）

| 用户给了什么 | Phase 0 动作 |
|---|---|
| 完整 A-E intel.md | 跳过 Phase 0，直接进 Phase 1 |
| phd-intel-brief 的 Brief（B 段已有）| 补 A、C、D、E |
| 只有岗位 URL / 招聘文本 | A-E 全建 |

### 可选参数

| 参数 | 用途 | 默认 |
|---|---|---|
| `cl_template=<path>` | 用户自有的 `.tex` 模板路径，skill 按它的结构填内容 | 用 §Phase 2 的 vanilla LaTeX 默认结构 |
| `output_dir=<path>` | 所有输出（intel.md / cover_letter.tex / pdf）的根目录 | `./applications/<position>/` |
| `confirm=true` | 非交互模式跳过 Phase 0 → 1 之间的 STOP 检查点 | 不传则交互模式必须等用户回 `confirm` |

### Style Profile（可选）

如果用户在 `~/.phd-doc-flow/style/profile.md` 有个人风格档案，开始写之前先读。否则按 `$METHODOLOGY` 通用 Voice calibration 规则。

## Workflow

### Phase 0: Intel Completion（如果 intel.md 不完整 / 不存在）

**目的**：把不完整的情报补到 A-E 全段——CL Block 4 才有 X→Y→Z 弹药。

#### intel.md 文件管理

| 情况 | 动作 |
|---|---|
| 用户给了 `intel.md=<path>` | 读那份；缺段补齐；写回**同一路径** |
| 用户给了 `brief=<path>` 或 `job_url=<URL>`，未指定 intel.md | **新建** intel.md，按 `$INTEL_TPL` 套模板 + 填可推导的段 |
| 用户什么 intel-类输入都没给，只有 `position=<...>` | 提示用户：「需要至少 1 个入口：intel.md / brief / job_url」 |

**新建路径**（按优先级）：
1. `output_dir=<path>` 用户传了 → `<output_dir>/intel.md`
2. 没传 output_dir → 默认 `./applications/<position>/intel.md`

**`position` 字段必须 sanitize**：只允许 `[a-zA-Z0-9_-]` 字符。`position=../../etc` 或含 `/` 等路径分隔符 → 立即报错"position contains invalid characters"，不进 Phase 0。

**目标路径已存在文件时**：停下问用户「skip / overwrite / merge」，不静默覆盖。

#### 网络抓取 fallback

入口 B / C 需要从网络抓取岗位 / 项目 / PI 信息。**WebFetch 不可靠时的降级路径**：

| 失败模式 | 动作 |
|---|---|
| 工具无 WebFetch（如 Codex 无 web） | 立即问用户："请粘贴岗位公告全文"，把粘贴内容作为 A 段输入 |
| URL 是 PDF | 告知用户"无法直读 PDF，请粘贴文本" |
| URL 需登录（多数德国 portal）| 同上 — 让用户粘贴 |
| URL 是 JS-only 页面（fetched 内容多为 boilerplate）| 同上 — 告知 "页面 JS 渲染，请粘贴可读文本" |
| WebFetch 抓到内容 < 200 字 | 告知 "抓取内容过短"，让用户粘贴 |
| 抓到的内容缺关键字段（截止日期、资助、必备要求）| 标 `(待用户核验)`，不编造 |

**绝不编造**：数字 / 截止日期 / PI 姓名 / 项目名都从证据来源抽取；找不到就 `(待核验)` 标记，让用户补。

**完整度自查**：

| 段 | 完整定义 |
|---|---|
| A | ≥ 5/12 字段 + 必备要求 ≥ 3 条 |
| B | B1 项目 6 字段 OR B2 PI 6 字段 全部填 |
| **C** | **≥ 3 条完整 X→Y→Z chains + Priority** |
| D | PI vocabulary ≥ 5 词 + Block 重点分配 |
| E | 材料清单 + 提交时间线 |

**缺啥补啥**（详见 `$INTEL_METHOD`）：

1. **A 缺**：WebFetch 岗位 URL → 12 字段抽取（不确定字段标 `(待核验)`，找不到就让用户粘贴文本——见上面 fallback 表）
2. **B 缺**：用户跑过 phd-intel-brief 就粘 Brief；否则启动单目标深调研（参考 [`phd-intel-brief`](https://github.com/Noah0025/phd-intel-brief) 方法论）
3. **C 缺（最关键）**：

   **3a. 找 X 输入源**（按优先级）：
   - 优先：用户传了 `capability_network=<path>` 参数，或本地有 `~/.phd-doc-flow/capability/*.md` → 从中抽 X（具体行为 / 工件）
   - 次选：用户在 obsidian-capability-network repo 跑过 → 让用户给路径
   - **fallback（最关键）**：**两者都没有时，必须显式向用户索取**：

     ```
     "我需要你提供 3-5 个具体的过去工作产物或行为，用来构造 X→Y→Z 链条。

     请按这个格式列出：
       - 工件 1：[具体名词，如「2024 年某项目用 [方法] 完成 [任务]」]
       - 工件 2：[同上]
       - 工件 3：[同上]
       ...

     不要写 'good at X' 这种抽象能力，要具体的「做过什么 / 产出什么」。"
     ```

     **等用户回复后再继续**，不要拿空概念硬推。

   **3b. 构造 X→Y→Z**：对每条岗位需求（来自 A 段），从用户 X 库里找最匹配的：
   - X：具体行为 / 工件（用户已给）
   - Y：因此能解决的问题类型（推理）
   - Z：项目里的具体任务（来自 B 段）

   **3c. 反模式自检**：构造完后扫一遍——X 是不是抽象能力？Z 是不是笼统贡献？如果是，回 3a 重新索取。

   标 Priority（Critical / Important / Nice-to-have），选 3-5 条进 Block 4。

4. **D 缺**：从 B2 抽 PI vocabulary 5-8 词 + 决定 Block 重点分配
5. **E 缺**：从 A 段提交要求列材料 + 时间线

#### Phase 0 → Phase 1 之间的强制检查点

**这一步不可跳过**。Phase 0 输出完整 intel.md 后：

1. 把 intel.md 路径告诉用户
2. **明确列出所有 `(待核验)` 标记的字段** + 所有 C 段推断的 X→Y→Z chains
3. **暂停**，输出固定提示：

   ```
   intel.md 已写入 <path>。请 review，特别确认：
   - 3-5 条 X→Y→Z chains（C 段）
   - 所有 (待核验) 字段

   回复 `confirm` 进入 Phase 1（CL 起草）；
   或者列出需要修改的项（"chain 2 改成..." / "deadline 应该是..."），我会更新后再问。
   ```

4. **必须收到 `confirm` 或修订指令**才进 Phase 1。空 chains / 错 chains 会污染整个 CL Block 4，不能默认通过。

在非交互 agent 模式下（CI / 批量），这条 STOP 用日志输出强制性提示，等下一次 invocation 带 `confirm=true` 参数才继续。

### Phase 1: Drafting

按 `$METHODOLOGY` §Structure 的 5 Block 起草：

| Block | 目的 |
|---|---|
| 1 · Opening | 申请目标 + 研究汇聚（2-3 句，**不**用 "I am writing to apply"）|
| 2 · Recent Work | 最近一段最相关研究（4-6 句，讲问题 + 视角，不堆工具）|
| **3 · Reflection** | **反思与问题溢出**（**关键段**：我做 Y → 发现 Z 没解决 → Z 正是项目要做的）|
| 4 · Contribution | 贡献 + 韧性（X→Y→Z 链条，不写「我相信我能」）|
| 5 · Closing | 收尾（2-3 句，不写 5 年规划）|

#### Block 3 公式

```
承认自己工作的 1-2 个具体局限
   ↓
显示这些局限指向更深的问题
   ↓
反思自然引向 PhD 项目（「我识别的问题正是这个项目要做的」）
   ↓
1-2 句体现你理解项目的具体技术路径
```

#### Writing rules（关键约束）

- `I am writing to apply for...` → **0 次**（zero differentiation）
- `particularly` ≤ 2 次
- `I am interested/motivated` ≤ 1 次，且同句内带证据
- `I have demonstrated / proven / shown` → **0 次**（改 present-tense）
- `I believe I am an excellent candidate` → **0 次**
- Em-dash（`—`）≤ 1 次
- 单段 ≤ 6 句，单段 ≤ PDF 编译后 8 行
- **发表清单**必须 1 句话提论文数 + 顶刊
- **至少 1 处量化数据**（数据集大小、空间单位、参数数、发表数）
- 不复述岗位词条
- 不写本科课程/项目（除非是关键要求唯一证据）

#### Anti-AI / sand-mixing

故意保留几处典型学生写作的不完美：

- 1 句解释稍微超出必要
- 1 处坦白（"though I am aware that..."）
- 1 处略不顺的过渡
- 段落长度不均

整封信不应读起来像每句都被单独优化。

### Phase 2: Length Verification

目标 **1 页**。

```bash
# 标准编译流程（推荐 tectonic，可换 Overleaf）
mkdir -p <output_dir>
cd <output_dir>
# 写 cover_letter.tex
tectonic cover_letter.tex 2>&1
pdfinfo cover_letter.pdf | grep Pages
```

不装 tectonic 时：输出 `.tex` + 信件正文文本，让用户手动编译。

#### LaTeX 骨架来源

默认读 `$CL_TEMPLATE`（仓库 `templates/cover_letter_template.tex`）：vanilla `article` 类，无自定义 macro，任何 LaTeX 工具能编。

模板里：
- Header 占位：`Your City, \today` + `[Recipient Name] / [Department / Institution] / [Address]`
- Salutation 占位：`Dear [Salutation],`
- Block 1-5 占位：每段一个 `[Block N 内容]`，按当前 application 填写
- Sign-off 占位：`Sincerely, [Your Name]`

**用户覆盖**：传 `cl_template=<path>` 给 phd-cl，按用户的 `.tex` 骨架填内容，不读默认 `$CL_TEMPLATE`。

#### Word count calibration

| margin | 1 页字数 |
|---|---|
| 1.75cm（默认）| ~450-480 字 |
| 1.6cm（紧凑）| ~500-520 字 |
| 2.0cm | ~400-430 字 |

#### Trimming priority（> 1 页时）

0. **首先**：扫所有段落找孤儿词（1-2 字在最后一行）—— 免费空间
1. Block 4：删最弱的 X→Y→Z 链条
2. Block 3：压缩 1 个 limitation 进从句
3. Block 2：删 1 句环境/上下文
4. Block 5：压到 1-2 句
5. **永不**删 Block 1 或 Block 3 核心逻辑

### Phase 3: Self-Review Checklist

呈现 draft 前逐条检：

- [ ] PI 能识别你能做哪些具体项目任务？
- [ ] 有 1-2 处指出自己工作局限？
- [ ] 流程是否 convergence → evidence → reflection → contribution → close？
- [ ] 删任何一句会丢信息吗？
- [ ] 词汇回响 PI 框架（不抄袭）？
- [ ] 每个 "I am interested in X" 后都同一句带证据？
- [ ] 有具体方法/工具/模型名，不只类别？
- [ ] 词数在目标范围内？
- [ ] **Anti-AI sand-mixing 自检**：是否有 1 处真诚兴奋 / 1 处坦白 / 1 处略不顺过渡 / 段长不均？（详见 §Writing rules → Anti-AI / sand-mixing）

### Phase 4: Output

1. 写 `.tex` 到 `<output_dir>/cover_letter.tex`，原地编译 → `cover_letter.pdf`
2. 按 `$NOTES_TPL` 模板生成 `cl_notes.md`，记录所有策略选择（Opening Strategy / Block 2 Focus / Block 3 Limitations / Block 4 Contributions / Key Gap Acknowledged / Anti-AI Measures）

呈现给用户：

1. 编译后的 PDF 位置（或 `.tex` 文本如果编译失败）
2. Word count
3. Deadline 提醒（如 intel.md 里有）
4. **1-2 个最大的策略选择**（让用户能 push back）

## Reviewing an Existing CL

当用户让 review（不是生成）：

1. 读 intel.md（没有就跑 phd-intel-brief）
2. 按 5 Block 给每段打分
3. 标记：
   - Tell 不 show 的句子
   - 缺失的 X→Y→Z 链条
   - 段落间重复内容
   - 字数 / 页数问题
   - 信件重点 vs 岗位优先级错位
   - 可以镜像 PI 词汇的机会
4. 给诊断表，问要不要 rewrite

## CL-CV Consistency

写完 CL 后建议跑 `cv-tailor` 让 CV 跟 CL 对齐。

CL-CV 一致性 4 条核心规则（详见 `$CONSISTENCY`）：

- CL 提到的方法 / 工具 → CV bullet 必须出现
- CL 提到的机构 / 经历 → CV Research Experience 必须出现
- CL 量化数字 → CV 必须可验证、精确一致
- CL Research Profile 主轴 → CV Research Profile 主轴一致

## Anti-patterns

| Pattern | Why | Fix |
|---|---|---|
| "I am writing to apply for..." 开场 | 零信息 | 用研究定位开场 |
| 一段未来意图 | Tell 不 show | 反思过去工作自然指向未来 |
| 复述岗位词条 | 浅层 engagement | 自己分析词汇重述 |
| 防御式 gap 解释 | 把弱点放中心 | 1 句前瞻：「I aim to extend X into Y」|
| 技术栈段落 | 像 CV 附录 | 工具嵌进研究叙述 |
| 多段 motivation | Motivation 由 problem awareness 展现 | Block 3 就是 motivation |
| "I believe I would be an asset" | 空 claim | 命名具体资产 |

## Related

- [`cv-tailor`](../cv-tailor/SKILL.md) — 跑完 CL 后让 CV 对齐
- [`phd-intel-brief`](https://github.com/Noah0025/phd-intel-brief) — 产出 Brief（intel.md 的 B 段来源）
