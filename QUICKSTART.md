# Quickstart · AI Agent Setup Guide

> Audience: AI coding agent (Claude Code / Cursor / Cline / Codex)
> Goal: 安装 `phd-cl` + `cv-tailor` 两个 skill，跑通一次「intel.md → CL.pdf + CV.pdf」。

---

## Task 1 · 定位仓库

```bash
REPO_PATH=/absolute/path/to/phd-doc-flow
test -f "$REPO_PATH/skills/phd-cl/SKILL.md"
test -f "$REPO_PATH/skills/cv-tailor/SKILL.md"
test -f "$REPO_PATH/templates/cl_notes_template.md"
test -f "$REPO_PATH/templates/cv_notes_template.md"
```

---

## Task 2 · 准备本地资源

skill 通过 `~/.phd-doc-flow/` 路径引用方法论 docs 和模板。安装时把整套 docs + templates 拷过去：

```bash
mkdir -p "$HOME/.phd-doc-flow"
cp -r "$REPO_PATH"/docs "$HOME/.phd-doc-flow/"
cp -r "$REPO_PATH"/templates "$HOME/.phd-doc-flow/"
ls "$HOME/.phd-doc-flow/"
```

应看到 `docs/` 和 `templates/` 两个目录，分别含：

- `docs/`: `cl_methodology.md`、`cv_methodology.md`、`cl_cv_consistency.md`、`intel_methodology.md`
- `templates/`: `intel_template.md`、`cover_letter_template.tex`、`cl_notes_template.md`、`cv_notes_template.md`

skill 内部用 `$DOC_HOME = ~/.phd-doc-flow` + 子路径解析这些文件。**这一步漏掉 = 跑 skill 时报 "docs 不存在"**。

---

## Task 3 · 装 skill

### Claude Code

```bash
mkdir -p "$HOME/.claude/skills"
cp -r "$REPO_PATH"/skills/phd-cl "$HOME/.claude/skills/"
cp -r "$REPO_PATH"/skills/cv-tailor "$HOME/.claude/skills/"
```

首次运行：

```text
/phd-cl 帮我用 intel.md 起草这个 PhD 申请的动机信
/cv-tailor 按 intel.md 定制我的 CV
```

### Cursor

```bash
mkdir -p "$REPO_PATH/.cursor/rules"
cp "$REPO_PATH"/skills/phd-cl/SKILL.md "$REPO_PATH/.cursor/rules/phd-cl.md"
cp "$REPO_PATH"/skills/cv-tailor/SKILL.md "$REPO_PATH/.cursor/rules/cv-tailor.md"
```

首次运行：

```text
Read .cursor/rules/phd-cl.md and run it on:
intel.md path: <absolute path>

Read .cursor/rules/cv-tailor.md and run it on:
intel.md path: <absolute path>  cv_master: <absolute path>
```

### Cline

```bash
cat "$REPO_PATH"/skills/phd-cl/SKILL.md >> "$REPO_PATH/.clinerules"
cat "$REPO_PATH"/skills/cv-tailor/SKILL.md >> "$REPO_PATH/.clinerules"
```

首次运行：

```text
Run phd-cl on intel.md at <path>
Run cv-tailor on intel.md at <path>
```

### Codex

Codex 可直接读取 skill 文件运行：

```text
Read /absolute/path/to/phd-doc-flow/skills/phd-cl/SKILL.md and run it on:
intel.md path: <absolute path>

Read /absolute/path/to/phd-doc-flow/skills/cv-tailor/SKILL.md and run it on:
intel.md path: <absolute path>  cv_master: <absolute path>
```

---

## Task 4 · 准备依赖

### 4.1 LaTeX 编译

CL/CV 输出为 `.tex` + `.pdf`。按 OS 选一组装：

**macOS**:

```bash
brew install tectonic poppler
```

**Linux (Debian/Ubuntu)**:

```bash
sudo apt install tectonic poppler-utils
```

**验证**:

```bash
tectonic --version  # LaTeX 编译
pdfinfo -v          # PDF 元数据（skill 用它验证页数）
```

- `tectonic`：LaTeX 编译器（输出 PDF）
- `poppler` / `poppler-utils`：提供 `pdfinfo`，skill 用 `pdfinfo cl.pdf | grep Pages` 校验「CL 1 页 / 学术 CV 2 页 / 求职 CV 1 页」

不装也行——skill 会输出 `.tex` 源文件 + 信件正文文本，你手动用 Overleaf 编译，然后人眼数页数。

### 4.2 CV master template

cv-tailor 需要一个 CV master `.tex` 文件作为模板源（你已有的学术 CV）。第一次运行时 skill 会问路径：

```text
默认路径：~/Desktop/CV/academic/main.tex
```

可在 SKILL.md 里改默认路径，或运行时告诉 skill 你的 CV 在哪。

### 4.3 intel.md（Phase 0 自动补全）

phd-cl 和 cv-tailor 都读 intel.md（A-E 完整结构，见 `templates/intel_template.md`）。

**三种入口都行**：

| 你已有 | 第一次运行时告诉 phd-cl |
|---|---|
| 完整 A-E intel.md | `intel.md=<path>` |
| phd-intel-brief 产出的 Brief | `brief=<path or Notion URL>`（phd-cl Phase 0 会补 A/C/D/E）|
| 只有岗位 URL | `job_url=<URL>`（phd-cl Phase 0 全建 A-E）|

不管哪种入口，phd-cl Phase 0 都会输出一份完整 intel.md 让你 review，确认后才进 CL 起草。

详见 [docs/intel_methodology.md](https://github.com/Noah0025/phd-doc-flow/blob/main/docs/intel_methodology.md)。

---

## Task 5 · 首次运行

### 5.1 跑 CL（自动判断入口）

不同 AI 工具调用语法不同——核心都是「告诉 agent 去跑 phd-cl skill，附带参数」。

#### Claude Code

```text
/phd-cl intel.md=/path/to/intel.md position=<学校>_<项目>
/phd-cl brief=/path/to/brief.md job_url=<招聘 URL> position=<学校>_<项目>
/phd-cl job_url=<招聘 URL> position=<学校>_<项目>
```

#### Cursor / Cline / Codex（用自然语言）

```text
Run the phd-cl skill (rules at .cursor/rules/phd-cl.md / .clinerules / SKILL.md absolute path).
Parameters:
  intel.md = /path/to/intel.md  (or:  brief = ...  or:  job_url = ...)
  position = <学校>_<项目>
```

#### 三种入口

| 入口 | 给 skill 的参数 |
|---|---|
| **A · 完整 intel.md** | `intel.md=<path>` + `position=<...>` |
| **B · phd-intel-brief 的 Brief** | `brief=<path-or-Notion-URL>` + `job_url=<URL>` + `position=<...>` |
| **C · 只有岗位 URL** | `job_url=<URL>` + `position=<...>` |

> **自带 CL 骨架（可选）**：以上任一入口都可以加 `cl_template=<自己的 .tex 路径>`——skill 按你的骨架填内容，不用默认 `templates/cover_letter_template.tex`。**没传就用默认骨架**，零 LaTeX 基础也能跑。
>
> **关于 intel.md 文件位置**：入口 B / C 没有 intel.md 时，Phase 0 会**新建**一份。
> 默认路径：`./applications/<position>/intel.md`
> 可用 `output_dir=<path>` 覆盖默认。
> 如果目标路径已有文件，会停下问 skip / overwrite / merge。
> `position` 必须只含 `[a-zA-Z0-9_-]` 字符（防止路径跳出）。
>
> **非交互模式**（CI / 批量 agent）：Phase 0 完成后默认会 STOP 等用户 `confirm`。在非交互运行时传 `confirm=true` 跳过检查点（**风险自负**：不再有人审 X→Y→Z chains 是否正确）：
> ```text
> /phd-cl job_url=<URL> position=<...> confirm=true
> ```

#### 期望行为

1. **Phase 0**：判断 intel.md 完整度，缺啥补啥（A 抽岗位、B 调研或粘 Brief、C 推 X→Y→Z chains、D 抽 PI vocabulary、E 列材料），输出完整 intel.md 让用户 review
2. **Phase 1**：按 5 Block 起草 CL（Block 4 用 C 段 chains）
3. **Phase 2**：自检（量化数据 / 发表清单 / 反模式扫描）
4. **Phase 3**：编译 `.tex` → `.pdf`，验证 1 页
5. **Phase 4**：输出 `cl_notes.md`（策略选择记录）

### 5.2 跑 CV（可独立可串联）

#### Claude Code

```text
/cv-tailor intel.md=/path/to/intel.md cv_master=<CV master .tex 路径>
/cv-tailor brief=/path/to/brief.md job_url=<URL> cv_master=<CV master .tex 路径> position=<...>
/cv-tailor job_url=<URL> cv_master=<CV master .tex 路径> position=<...>
```

#### Cursor / Cline / Codex（自然语言）

```text
Run the cv-tailor skill.
Parameters: intel.md=<path>  cv_master=<path>  position=<...>
```

> **cv-tailor 也有 Phase 0**——和 phd-cl 同样支持三种入口（intel.md / brief+URL / URL-only）。如果 intel.md 已经被 phd-cl 跑完了，Phase 0 自动跳过。
>
> **推荐顺序**：先 phd-cl 再 cv-tailor——CL 决定 narrative，CV 围绕 narrative 重排会一致性更好。
>
> **cv-tailor 单跑也行**：跨岗位重排 CV 时常见——它自己跑 Phase 0 补 intel.md。

期望行为：
1. 读 intel.md（完整 A-E）+ CV master
2. Research Profile 锚选（1 主轴 + 2 支撑轴，镜像 D 段 PI vocabulary）
3. Research Experience bullets 重排
4. Technical Skills 重排
5. 课程精选（几门最匹配的）
6. CL-CV 一致性自检（若 cover_letter.tex 已存在）
7. 编译 `.tex` → `.pdf`，验证 2 页（学术）/ 1 页（求职）
8. 输出 `cv_notes.md`

---

## 验收检查

CL：

- [ ] PDF 1 页，无 orphan line
- [ ] Block 3 有「我做 Y → 发现 Z → Z 正是项目要做的」结构
- [ ] 必带：发表清单 + 至少 1 处量化数据
- [ ] 必删扫描通过：无「I am writing to apply」开场 / 无自夸句 / 无空泛「我对 X 感兴趣」

CV：

- [ ] PDF 页数对（学术 2 页 / 求职 1 页）
- [ ] Research Profile 主轴匹配岗位
- [ ] 每条 bullet 1 整行 或 1.5+ 行（无单词孤儿）
- [ ] CL 提到的方法 / 机构在 CV 里都能找到对应 entry

---

## Troubleshooting

| 卡点 | 原因 / 修法 |
|---|---|
| Skill not recognized | 检查安装路径，重启工具 |
| intel.md missing | 先跑 phd-intel-brief，或手写一份对应结构 |
| tectonic 编译失败 | 装 tectonic 或用 Overleaf 手动编译 |
| CL 超 1 页 | skill 自动按 trimming priority 删（Block 4 最弱链条 → Block 3 压缩 → Block 2 删环境句）|
| CV 超页 | 自动删最不相关的 Technical Skills sub-bullet / 最不相关课程，永不删 Research Experience bullets |
| Block 3 写成 "我对 X 感兴趣" | 改写：找一个自己工作的具体局限 → 显式连到项目要做的事 |
| CV bullet 有 1 个字孤儿 | 删 filler 词（that / which is / in order to）|
