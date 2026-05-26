# CL-CV Consistency · 闭环自检

> **CL 驱动叙事，CV 支撑事实。** 两份文件被同一双眼读到，必须像同一个人写的。

---

## 核心规则

```
CL 提到 X  →  CV 必带 X 的对应 entry
```

CL 是给读者讲故事——你为什么适合这个项目。CV 是给读者验证这个故事的证据库。

任何 CL 里提到的：

- **方法** / 工具 / 模型 → CV bullet 必须出现
- **机构** / 合作 / 实习 → CV Research Experience 必须出现
- **量化数据**（数据集大小、参数数、发表数）→ CV 必须可推导

否则评审一翻 CV 就发现 CL 在自夸或不严谨。

---

## 一致性检查清单

跑过 phd-cl 和 cv-tailor 后，做一遍：

### 1. 方法 / 工具一致

- [ ] CL Block 2 提到的具体方法（如 "[方法 M]"、"[技术 N]"），CV Technical Skills 或 Research Experience bullets 里能找到
- [ ] CL Block 4 提到的能力（"[能力描述]"），CV 有对应 entry 或 sub-bullet
- [ ] 没有 CL 提了但 CV 不存在的工具——这是红牌

### 2. 机构 / 经历一致

- [ ] CL Block 2 提到的研究环境（机构 / 合作伙伴），CV Research Experience 有对应条目
- [ ] CL 提到的实习，CV 实习段有对应日期 + 内容
- [ ] 没有 CL 提了但 CV 没列的经历

### 3. 量化数据一致

- [ ] CL 提到的数字（数据集大小、空间单位、参数数、发表数），CV 可验证
- [ ] CV 量化数字与 CL 量化数字**完全一致**（不是约等、不是"超过"——精确数字）
- [ ] 发表数：CL 和 CV 的发表清单必须严格匹配

### 4. 措辞 / 框架一致

- [ ] CL Research Profile（开场）的主轴 = CV Research Profile 的主轴
- [ ] CL 用的 PI vocabulary，CV 关键 bullets 也镜像了同样词汇
- [ ] 没有 CL 强调 "modeling" 但 CV 把 "modeling" 类别排在最后这种矛盾

### 5. 优先级一致

- [ ] CL Block 4 最强调的能力 = CV Technical Skills 第一类别
- [ ] CL Block 2 主讲的研究 = CV Research Experience 第一条
- [ ] 没有 CL 主打 A 但 CV 突出 B

---

## 不一致的 4 种典型

| 类型 | 表现 | 修法 |
|---|---|---|
| CL 提了 CV 没列 | "I used Method M" in CL but Method M not in CV | 加 CV bullet，**或**改 CL 用 CV 有的方法 |
| CV 强调 CL 不提 | CV Technical Skills 顶部是 [类别 A]，但 CL 只讲 [类别 B] | 重排 CV 让顶部匹配 CL 主线 |
| 量化数字矛盾 | CL 写 "200+ samples"，CV 写 "230 samples" | 改两边一致（用精确数字）|
| 主轴定位矛盾 | CL 写 "[定位 A]"，CV Research Profile 写 "[定位 B]" | 改 CV Profile 匹配 CL |

---

## 何时改 CL，何时改 CV

| 情况 | 改哪个 |
|---|---|
| CL 的 narrative 是匹配岗位最好的版本 | **改 CV** 跟上 |
| CV 反映的事实更扎实 | **改 CL** 用事实可证的版本 |
| 两者都没问题但角度不同 | **重做 Mapping**（intel.md），从源头对齐 |

**默认 CL 驱动**——因为 CL 是给读者讲的故事，故事一旦定，CV 围绕故事支撑。

但**禁止改 CV 的事实**——如果 CL 说了 CV 不能证实的事，**改 CL**，不动 CV。

---

## 工具支持

- `phd-cl` skill 跑完，会自动生成 `cl_notes.md` 记录 Block 1-5 的具体选择
- `cv-tailor` skill 跑完，会自动跑一遍 Step 5 一致性检查，对比 `cl_notes.md` 和最终 CV
- 矛盾会在 `cv_notes.md` 里标记，让你最终通读决定

---

## 反模式

| 反模式 | 后果 |
|---|---|
| 写完 CL 再独立写 CV，不交叉对齐 | 两份文件像不同人写的 |
| 用 CV 模板生成 CL 内容（bullet → 散文）| CL 读起来像列表分行扩写 |
| CL 自夸 + CV 平淡 | 评审觉得 CL 浮夸 |
| CL 谦虚 + CV 自夸 | 评审觉得人设分裂 |

记住：**评审会同时读两份**。一份信任来自一致，一份不信任来自矛盾。
