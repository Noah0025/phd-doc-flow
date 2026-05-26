---
name: CV Notes Template
description: cv-tailor skill 跑完后生成的改动记录文档模板
---

# CV Notes — <school>_<project>

> 每次跑 cv-tailor 后自动生成，记录定制改动，便于追溯和后续迭代。

---

## Research Profile Axis

- 主轴：<列出主轴>
- 支撑轴 1：<列出>
- 支撑轴 2：<列出>
- 选这个组合的原因：<一句话——基于 intel.md 哪一段>
- PI vocabulary 镜像了哪些词：<列出 2-3 个>

---

## Reordering

### Research Experience bullets

| Entry | 原顺序 | 新顺序 | 原因 |
|---|---|---|---|
| [实习/论文 1] | 1, 2, 3 | 2, 1, 3 | bullet 2 提到 [岗位关键技能] |
| [实习/论文 2] | 1, 2 | 1, 2 | 无需改 |

### Technical Skills 类别

| 类别 | 原位置 | 新位置 |
|---|---|---|
| [类别 A] | 3 | 1 |
| [类别 B] | 1 | 2 |

---

## Courses Selected (4)

| 课程 | 成绩 | 入选原因 |
|---|---|---|
| <课程 1> | <成绩> | <主题直接相关 / 方法学覆盖> |
| <课程 2> | | |
| <课程 3> | | |
| <课程 4> | | |

**未入选**（成绩单里其他课程，简短记录原因，便于下次复用判断）：
- <课程 X>：<原因——不相关 / 太基础 / 已有更好替代>

---

## CL-CV Consistency Check

> 比对 cover_letter.tex 后发现的差异

| 项 | CL | CV | 调整 |
|---|---|---|---|
| 方法 | "[方法 M] with [子技术]" | 已在 Technical Skills | ✅ 一致 |
| 机构 | "at <Institution>" | Research Experience 第 2 条 | ✅ 一致 |
| 数字 | "200+ samples" | "230 samples" | ⚠️ CL 改 "230 samples" 或 CV 保持精确 |

---

## Page Verification

- 编译页数：<N>
- 目标：<2 / 1>
- 孤儿词扫描：[ ] 无孤儿词  [ ] 修复了 N 处

---

## Omitted

> 出于精选删除的内容（保留在 master，不进当前 CV）

- <经历 / bullet / 课程>：<删除原因——不相关>

---

## Trimming / Expansion

如果出现页数问题，记录解决路径：

- 超页：删了 [Technical Skills 第 N 个 sub-bullet] → 现在 2 页 ✅
- 不足页：扩了 [研究经历 X 第 N 条 bullet 的细节] → 现在 1.5 行 ✅
