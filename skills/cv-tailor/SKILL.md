---
name: cv-tailor
description: 按岗位定制学术 CV——Research Profile 锚选 + bullets / Technical Skills 重排 + 课程精选 + CL-CV 一致性自检。用法：/cv-tailor intel.md=<path> cv_master=<path>
---

# CV Tailoring Skill

调整学术 CV master 模板，强调与岗位最相关的经历，保持事实准确。

## CONFIG

```text
DOC_HOME       = ~/.phd-doc-flow
METHODOLOGY    = $DOC_HOME/docs/cv_methodology.md
INTEL_METHOD   = $DOC_HOME/docs/intel_methodology.md    # Phase 0 情报补全方法
CONSISTENCY    = $DOC_HOME/docs/cl_cv_consistency.md
INTEL_TPL      = $DOC_HOME/templates/intel_template.md  # intel.md A-E 模板
NOTES_TPL      = $DOC_HOME/templates/cv_notes_template.md
```

## 核心原则

CV 是事实文档——**永不编造、夸大、误导**。定制 = **重排、精选、改写措辞**，不是发明。

完整方法论读 `$METHODOLOGY`。

## Inputs

### A. CV master template

用户已有的学术 CV `.tex` 文件。路径由用户提供（参数 `cv_master=<path>`）。

模式：

| 模式 | 目标 | 默认路径 |
|---|---|---|
| 学术（PhD/postdoc） | 2 页 | `<CV master>/academic/main.tex` |
| 求职（industry） | 1 页 | `<CV master>/job/main.tex` |

模式由调用方决定，或用户指定。**默认学术**。

### B. intel.md（A-E 完整结构）

路径由用户提供（参数 `intel.md=<path>`）。结构详见 `$INTEL_TPL`。

cv-tailor **自带 Phase 0**——和 phd-cl 同样支持三种入口：
- `intel.md=<path>` 完整 intel.md
- `brief=<path>` + `job_url=<URL>` Brief + 招聘 URL
- `job_url=<URL>` 只有招聘 URL

Phase 0 行为见下面 §Workflow Phase 0。

### 可选参数

| 参数 | 用途 | 默认 |
|---|---|---|
| `cv_master=<path>` | 用户的 CV master `.tex` 文件 | 必传，无默认 |
| `output_dir=<path>` | 所有输出（intel.md / cv.tex / pdf）的根目录 | `./applications/<position>/` |
| `confirm=true` | 非交互模式跳过 Phase 0 → 1 之间的 STOP 检查点 | 不传则交互模式必须等用户回 `confirm` |

**推荐使用顺序**：先跑 phd-cl，再跑 cv-tailor——CL 决定 narrative，CV 围绕 narrative 重排，一致性最强。

**cv-tailor 单跑也可以**（常见场景：跨岗位复用 CV）：Phase 0 自己跑，intel.md 自己建。如果发现 `cover_letter.tex` 已存在，Step 5 自动跑 CL-CV 一致性。

### C. cover_letter.tex（可选）

如果同岗位已生成 CL，Step 5 一致性检查会用到。路径在 `<output_dir>/cover_letter.tex`。

## Workflow

### Phase 0: Intel Completion（如果 intel.md 不完整 / 不存在）

**目的**：把不完整的情报补到 A-E 全段——CV Research Profile 锚选和 Step 5 一致性检查需要 D 段（PI vocabulary）和 C 段（与 CL 同源的 chains 用作 CV bullet 重排依据）。

**行为完全镜像 phd-cl Phase 0**，详见 `$INTEL_METHOD`：

- 三入口（intel.md / brief+job_url / job_url-only）自动判断
- 缺啥补啥：A（招聘）/ B（项目+PI）/ C（X→Y→Z chains，**必须索取用户工件**）/ D（PI vocab）/ E（材料）
- WebFetch 失败时让用户粘贴文本
- `position` 字段 sanitize（只允许 `[a-zA-Z0-9_-]`）
- 新建路径：`output_dir=<path>` > 默认 `./applications/<position>/intel.md`
- 已存在文件不静默覆盖（问 skip / overwrite / merge）
- 输出后 **STOP 等用户 `confirm`** 才进 Phase 1（Tailoring）

**与 phd-cl 的协同**：

| 调用顺序 | 行为 |
|---|---|
| phd-cl 先跑过（intel.md 已完整）| Phase 0 检测完整度 → 跳过 → 直接 Step 1 |
| cv-tailor 单跑（无 phd-cl） | Phase 0 跑全套（同 phd-cl 行为） |
| 两者并行被 invoke | 都跑 Phase 0，可能输出到同一 intel.md → 用 skip/merge 处理 |

## Tailoring Steps

### Step 1: Research Profile 锚选

CV 顶部 2 行 Research Profile 设定整份 CV 的定位。

按岗位定 **1 主轴 + 2 支撑轴**：

```
[岗位类型] 工程师 / 研究者，专注于 [主轴]。
研究在 [机构/项目] 进行，并有 [支撑轴 1] 和 [支撑轴 2] 经验。
```

如果 intel.md 有 PI Profile，**镜像 PI 的 framing vocabulary**。

### Step 2: Research Experience bullets 重排

对每条 Research Experience entry：

- **不新增**——只重排已有 bullets
- 最相关到岗位的 bullet 提到第一条
- 不相关的留着，但不在最前

### Step 3: Technical Skills 类别重排

按岗位最看重的类别提到顶部。类别内 2 个 sub-bullets 也按相关性排。

### Step 4: 课程精选（4 门）

从完整成绩单挑 4 门最匹配岗位的课。挑选准则：主题直接相关 > 方法学覆盖 > 成绩较高。

不堆全部——评审不会看 12 门课。

### Step 5: CL-CV 一致性

如果同岗位已生成 CL（检查 `<output_dir>/cover_letter.tex`），验证：

- CL 提到的每个经历，CV 都有对应 entry
- CL 高亮的技能 = CV 高亮的技能（重排顺序匹配）
- 标记任何矛盾——找到时**改 CV 匹配 CL**（CL 驱动叙事，CV 支撑）

详细规则见 `$CONSISTENCY`。

### Step 6: 孤儿词检查

编译后逐 bullet 检：

#### Method 1（源代码层代理）

`.tex` 文件里每条 bullet：

- 80-100 字符 → 1 整行
- 130-180 字符 → 1.5-2 行
- **100-130 字符 → 孤儿词候选**（1 字溢出新行）

#### Method 2（PDF 验证）

读编译后的 PDF，目视确认无 bullet 最后一行只有单词。

#### Fixes

| 情况 | 动作 |
|---|---|
| 1 词溢出 | 删 filler（"that"、"which is"、"in order to"）|
| 2-3 词溢出 | 加 qualifying phrase 撑到 1.5 行以上 |

## Page Count Verification

| 模式 | 目标 | 超页时修法 |
|---|---|---|
| 学术 | **2 页** | 1. 删最不相关 Technical Skills sub-bullet → 2. 删最不相关课程 → **永不**删 Research Experience bullets |
| 求职 | **1 页** | 同上 + 更激进精选 |

## Compilation

```bash
mkdir -p <output_dir>
cd <output_dir>
# 写 cv.tex
tectonic cv.tex 2>&1
pdfinfo cv.pdf | grep Pages
```

不装 tectonic 时输出 `.tex` 让用户手动编译。

## Output

1. 写 `cv.tex` 到 `<output_dir>/cv.tex`，原地编译 → `cv.pdf`
2. 按 `$NOTES_TPL` 模板生成 `cv_notes.md`，记录：
   - Research Profile 主轴 / 支撑轴选择 + 原因
   - 哪些 bullets 重排了
   - 哪 4 门课入选 + 原因
   - 与 CL 一致性发现的差异 + 调整

呈现给用户：

1. 编译后的 PDF 位置
2. 页数验证（学术 2 / 求职 1）
3. 改动摘要
4. 与 CL 的潜在矛盾（如有）

## What NOT to Change

- Education 结构（成绩、日期、论文题目）
- Publication 内容（**顺序可调** 按岗位相关性，但内容不动）
- Language Proficiency
- 个人 side projects 描述
- 本科论文描述（除非高度相关）

## Anti-patterns

| 反模式 | 失败原因 | 修法 |
|---|---|---|
| 给每个岗位写全新 CV | 工作量爆炸 + 失实风险 | 只重排 master 已有内容 |
| 堆全部经历 | 评审不读，重点稀释 | 精选 4 门课、按相关性重排 |
| 编 bullet 抬高匹配度 | 失实，面试穿帮 | 只重排不发明 |
| CV bullet 比 CL 详细 | CV 是事实清单，CL 是叙事 | 短 + 量化 + 关键词 |
| Research Profile 与 CL 开头矛盾 | 评审同时读两份 | 主轴用同样定位词汇 |

## Related

- [`phd-cl`](../phd-cl/SKILL.md) — 先跑 CL 起草，再用 cv-tailor 让 CV 对齐
- [`phd-intel-brief`](https://github.com/Noah0025/phd-intel-brief) — 产出 Brief（intel.md 的 B 段来源）
