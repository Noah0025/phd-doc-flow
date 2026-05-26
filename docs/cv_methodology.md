# CV Tailoring Methodology

> CV 是事实文档——永不编造、夸大、误导。
> 定制 = **重排、精选、改写措辞**，不是发明。

---

## 核心原则

CV master 是你的事实库。定制是把岗位最相关的事实**放到前面**，让评审 30 秒内能看到你与岗位的匹配点。

不能动的：
- Education 结构（成绩、日期、论文题目）
- 客观事实清单（发表、语言、获奖）
- 实习/项目的真实描述

可以动的：
- Research Profile 措辞（同样事实，不同表述）
- bullets 顺序
- Technical Skills 分类顺序与 sub-bullets 顺序
- 课程精选（从成绩单挑哪 4 门）
- 段落措辞细节（与岗位匹配的关键词上前）

---

## Inputs

### A. CV master template

你已有的学术 CV `.tex` 文件。两种模式：

| 模式 | 目标 | 默认路径 |
|---|---|---|
| 学术 (PhD/postdoc) | 2 页 | `<CV master>/academic/main.tex` |
| 求职 (industry) | 1 页 | `<CV master>/job/main.tex` |

模式由调用方决定（phd-application-workflow → 学术；job-application-workflow → 求职），或用户明确指定。

### B. intel.md

岗位 + 需求映射，结构同 `cl_methodology.md` §Inputs。

### C. README/Style Profile（可选）

如有个人写作风格档案，提取：
- Style Profile（Research Profile 词汇校准）
- 校准规则（孤儿词、格式约束）

---

## 6 Steps

### Step 1: Research Profile 锚选

CV 顶部 2 行 Research Profile 设定整份 CV 的定位。

按岗位定 **1 主轴 + 2 支撑轴**：

```
[岗位] 工程师 / 研究者，专注于 [主轴]。
研究在 [机构/项目] 进行，并有 [支撑轴 1] 和 [支撑轴 2] 经验。
```

主轴选什么取决于岗位关键词。如果 intel.md 里 PI Profile 存在，**镜像 PI 的 framing 词汇**。

**举例**（泛化模板）：

| 岗位类型 | 主轴 | 支撑轴 1 | 支撑轴 2 |
|---|---|---|---|
| 数据/统计岗 | 空间统计 / 机器学习 | 主题领域应用 | 工作流复现 |
| 应用/方法岗 | 主题领域建模 | 数据分析 | 方法对比 |
| 评估/分析岗 | 生命周期评估 / 影响评估 | 主题领域 | 政策应用 |

具体词汇按你的领域和 intel.md 的 PI vocabulary 选。

### Step 2: Research Experience bullets 重排

对每条 Research Experience entry：

- **不新增 bullet**——只重排已有的
- 最相关到岗位的 bullet 排第一
- 不相关的可以留着，但不要在最前

### Step 3: Technical Skills 类别重排

把岗位最看重的 Technical Skills 类别提到顶部。每类别内的 2 个 sub-bullet 也按相关性排序。

例：

- 申请 [方向 A] 岗 → "[与 A 相关的能力类别]" 提顶
- 申请 [方向 B] 岗 → "[与 B 相关的能力类别]" 提顶

### Step 4: 课程精选（4 门）

从完整成绩单挑 **4 门**最匹配岗位的课。

挑选准则：

| 优先 | 当 |
|---|---|
| 主题直接相关 | 课程名与岗位关键词重合 |
| 方法学覆盖 | 课程提供岗位需要的方法（统计、编程、建模）|
| 成绩较高 | 高分课程优先（增加可信度）|

不堆全部——评审不会看 12 门课。

### Step 5: CL-CV 一致性自检

如果同岗位已生成 CL，验证：

- CL 提到的每个经历，CV 都有对应 entry
- CL 高亮的技能 = CV 高亮的技能（重排顺序匹配）
- 标记任何矛盾——找到时**改 CV 匹配 CL**（CL 驱动叙事，CV 支撑）

### Step 6: 孤儿词检查

完成内容修改后，编译 PDF，目视检查每条 bullet：

#### Method 1（源代码层代理）

`.tex` 文件里每条 bullet 文本：

- 80-100 字符 → 1 整行（理想）
- 130-180 字符 → 1.5-2 行（理想）
- **100-130 字符 → 孤儿词候选**——1 个字会溢出新行

#### Method 2（PDF 验证）

读编译后的 PDF，目视确认无 bullet 最后一行只有单词。

#### 修法

| 情况 | 动作 |
|---|---|
| 1 词溢出 | 删 filler（"that"、"which is"、"in order to"）|
| 2-3 词溢出 | 加一个 qualifying phrase 撑到 1.5 行以上 |
| 目标 | 每 bullet **恰好 1 行 或 1.5+ 行** |

---

## Page Count Verification

| 模式 | 目标 | 超页时修法 |
|---|---|---|
| 学术（PhD） | **必须 2 页** | 1. 删最不相关的 Technical Skills sub-bullet → 2. 删最不相关课程 → **永不**删 Research Experience bullets |
| 求职（job） | **必须 1 页** | 同上，加上 Block 5 类压缩 |

---

## Compilation

```bash
# 标准流程（学术）
mkdir -p <output_dir>
cd <output_dir>
# 写 cv.tex
tectonic cv.tex 2>&1
pdfinfo cv.pdf | grep Pages
```

如果不用 tectonic，输出 `.tex` 让用户手动编译。

---

## What NOT to Change

| 项 | 原因 |
|---|---|
| Education 结构 | 客观事实 |
| Publication 内容 | 文献清单是事实——但**顺序可调**（按岗位主题相关性重排）|
| Language Proficiency | 所有申请共享 |
| 个人 side projects 的描述 | 一次写完，多岗位复用 |
| 本科论文描述 | 同上（除非高度相关）|

---

## Output

| 文件 | 路径 |
|---|---|
| Tailored CV 源 | `<output_dir>/cv.tex` |
| 编译后 PDF | `<output_dir>/cv.pdf` |
| 改动记录 | `cv_notes.md`（见 `templates/cv_notes_template.md`）|

记录里说明：
- Research Profile 主轴选了哪个、为什么
- 哪些 bullets 重排了
- 哪 4 门课入选、为什么
- 与 CL 一致性发现的差异 + 调整

---

## Anti-patterns

| 反模式 | 失败原因 | 修法 |
|---|---|---|
| 给每个岗位写全新 CV | 工作量爆炸 + 失实风险 | 只重排 master 已有内容 |
| 堆全部经历 | 评审不读，重点被稀释 | 精选 4 门课、按相关性重排 |
| 编 bullet 抬高匹配度 | 失实，面试一问就穿帮 | 只重排不发明 |
| CV bullet 比 CL 还详细 | CV 应是事实清单，CL 是叙事 | 短 + 量化 + 关键词 |
| Research Profile 与 CL 开头矛盾 | 评审同时读两份会发现 | 主轴用同样定位词汇 |
