# Intel Completion Methodology

> phd-doc-flow Phase 0：把不完整的情报补成完整的 A-E intel.md。
> 这一步发生在 CL 起草和 CV 定制**之前**——情报先齐，文书才有弹药。

---

## 为什么这一步在 phd-doc-flow 里

phd-doc-flow 写 CL Block 4 需要 X→Y→Z 链条。Chains 来自 **C. Strength-Requirement Mapping**——而这段 phd-intel-brief 不输出。

如果跳过这一步，你的 Block 4 会写出 "I have strong skills in X" 这种空 claim。

所以 phd-doc-flow 把 intel completion 作为 Phase 0，**确保情报到 CL 能用的程度**。

---

## 三种入口

| 入口 | 用户给了什么 | Phase 0 要做什么 |
|---|---|---|
| **A · 完整 intel.md** | A-E 全填好 | 跳过 Phase 0，直接进 CL/CV |
| **B · 部分情报**（如 phd-intel-brief 的 Brief）| B 段已有（项目 OR PI 调研） | 补 A、C、D、E |
| **C · 只有岗位 URL / 招聘文本** | 无 | A-E 全部从头建 |

---

## Phase 0 工作流

### Step 1 · 检查 intel.md 完整度

读用户给的 intel.md（如果有）。按 templates/intel_template.md 的 5 段结构，逐段判断：

| 段 | 完整定义 |
|---|---|
| A | 至少 5/12 字段 + 必备要求 ≥ 3 条 |
| B | B1 项目 6 字段 全部填 OR B2 PI 6 字段 全部填 |
| **C** | **≥3 条完整 X→Y→Z chains + Priority 标注** |
| D | PI vocabulary ≥ 5 词 + Block 重点分配 |
| E | 材料清单 5 项以上 + 提交时间线 |

输出缺口表给用户确认。

### Step 2 · 按缺口补段

#### 补 A · Job Ad Analysis

**输入**：岗位 URL / 招聘 PDF / 邮件邀请

**动作**：
1. WebFetch 抓岗位页
2. 按 12 字段抽信息
3. 标 "(待核验)" 在不确定字段（如 "录用规模"）
4. 不编造日期 / 资金 / 申请方

#### 补 B · Project & PI Investigation

**如果用户已跑过 phd-intel-brief**：
- 把 Brief 整段粘贴到 B 段对应位置（B1 项目模式 OR B2 PI 模式）

**如果没有**：
- 启动单目标深调研（参考 phd-intel-brief 的方法论：项目页 / PI 主页 / 近 3 年论文 / 资助页）
- 输出 B1 + B2（或其中一种，按项目 / PI 主导）

#### 补 C · Strength-Requirement Mapping（最关键）

**输入**：
- A 段必备要求 + 加分要求
- B 段（项目方法栈 / PI 词汇）
- 用户能力网络（如果跑过 [`obsidian-capability-network`](https://github.com/Noah0025/obsidian-capability-network)）OR 用户对话提供

**动作**：

1. 把每条岗位需求列出，逐条找用户对应强项
2. 对每个匹配，构造 X→Y→Z chain：
   - X：用户做过 / 会的（**具体行为或工件**，不是 "strong in X"）
   - Y：因此能解决的问题类型
   - Z：项目里能贡献的具体任务（来自 B 段）
3. 标 Priority（Critical / Important / Nice-to-have）
4. 选 3-5 条 Critical/Important 进 Block 4 chains
5. 标 1-2 个 acknowledged gaps（不是缺陷，是 "I look forward to extending..."）

**反模式**：

- ❌ Chain 写成 "I have X skill that would be useful for Z" — 缺 Y（机制）
- ❌ X 写成抽象能力（"good at modeling"）— 必须是具体行为或工件
- ❌ Z 写成笼统贡献（"contribute to the team"）— 必须来自 B 段项目任务

#### 补 D · Strategic Notes

**输入**：B 段 + A 段

**动作**：
1. 从 B2 PI 主页 / 近论文 抽 5-8 个 PI vocabulary
2. 决定 Block 重点分配（哪段经历放 Block 2，哪些 chains 放 Block 4 顺序）
3. 标 PI 写作风格（methods-heavy / conceptual / applied）
4. 标 differentiators（2-3 点用户独特优势）
5. 标 risks（要在 CL 弱化的点）

#### 补 E · Material Requirements

**输入**：A 段提交要求

**动作**：
1. 列每个材料 + 状态 + 备注
2. 反推时间线（T-7 / T-3 / T-1 / T-0）
3. 标推荐信状态（让用户决定何时联系推荐人）

### Step 3 · 输出完整 intel.md

把 A-E 全段写到 intel.md 文件，呈现给用户 review。

**写入路径规则**：

| 输入情况 | 写到哪 |
|---|---|
| 用户传了 `intel.md=<path>` | 写回同一路径（缺段补到原文件）|
| 用户传 `output_dir=<path>` | `<output_dir>/intel.md` |
| 都没传，仅有 `position=<...>` | 默认 `./applications/<position>/intel.md` |

**目标路径已存在**：停下问用户「skip / overwrite / merge」，不静默覆盖。

明确告诉用户：

1. 哪几段是从原始来源补的（Brief / 岗位 URL / 能力网络）
2. 哪几段是 inference（C 段 chains 需要用户验证）
3. 不确定的标 "(待核验)"

### Step 4 · 用户 review → 进 CL 起草

用户确认 intel.md 后，phd-cl 进 Phase 1（按 5 Block 起草）。

---

## 与上游 skill 的关系

| Skill | 关系 |
|---|---|
| [`phd-intel-brief`](https://github.com/Noah0025/phd-intel-brief) | **可选**。如果跑过，phd-doc-flow Phase 0 直接把 Brief 粘贴进 B 段，省一次调研 |
| [`obsidian-capability-network`](https://github.com/Noah0025/obsidian-capability-network) | **强烈推荐**。C 段 chains 需要从能力网络抽 X（具体行为 / 工件）。没有能力网络，X 容易写空 |
| [`phd-scout-flow`](https://github.com/Noah0025/phd-scout-flow) | 间接。phd-scout-flow 推进的目标 → phd-intel-brief 深调 → phd-doc-flow 文书 |

---

## 反模式

| 反模式 | 失败原因 | 修法 |
|---|---|---|
| 跳过 Phase 0 直接起草 CL | Block 4 必然写空 | 强制走 Phase 0，缺啥补啥 |
| C 段 chains 凭 Brief 推 | 没有能力网络支撑，X 抽象 | 先跑 obsidian-capability-network OR 让用户对话补充 |
| 把 Brief 当 intel.md 用 | 缺 A、C、D、E | 用 templates/intel_template.md 包住 Brief，补其余段 |
| Phase 0 跑完不让用户 review | 错的 chain 会污染整个 CL | Step 4 必须用户确认 |
