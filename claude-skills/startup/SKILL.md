---
name: startup
description: 开工接续助手。当用户说「开工」、「开始工作」、「我来了」、「上次做到哪」、「我们继续」、「接下来呢」、「接续工作」、「来吧」等任何要接续上次工作的请求时，请一定要使用此技能。本技能会读取 Obsidian 工作笔记、回报上次进度、检查 git 状态（含远端 fetch）、建议下一步该做什么。
---

# 开工接续助手

新对话开始时，帮用户快速进入「上次做到哪」的上下文，避免从零开始解释。

## 核心原则

1. **不主动 git pull**（避免覆盖用户本地未 commit 的变动，只提醒「要不要 pull」）
2. **30 分钟内 fetch 过就跳过**（避免单台多对话冗余）
3. **若 vault 没有对应工作笔记就回报 + 询问**，不乱建文件
4. **跟 `/收工` skill 是「对偶」关系**：收工存进去、开工读出来

## ⚠️ 执行环境（重要）

本机是 Windows，下面所有 git / 文件检查命令**必须用 PowerShell 工具执行，禁止用 Bash 工具**。
Bash 工具走的是 `/usr/bin/bash`，不认识 `Test-Path`、`Get-Item`、`$null` 等 PowerShell 语法，会报
`syntax error near unexpected token 'Test-Path'`（exit 2）。代码块标 `powershell` 不等于会进 PowerShell——要主动选 PowerShell 工具。

## 开工 SOP（依序执行）

### 步骤 1：判断工作目录
- 从 `$PWD` 获取当前目录
- 确认是否在 SynologyDrive 内（路径含 `SynologyDrive`）
- 确认是否是 git repo（`.git` 目录存在）
- 都符合 → 记下 `REPO_NAME`（文件夹名称）

若不符合 → 「当前工作目录不是 SynologyDrive 内的 git repo，无法接续上次工作」并退出。

### 步骤 2：找对应的 Obsidian 工作笔记
- 对应路径：`E:\SynologyDrive\2ndbrain\<REPO_NAME>\工作笔记.md`
- 用 Read 工具读取
- 找不到 → 提醒「建议先用 new-project 技能（说『新建项目』）初始化」+ 仍继续做 git 检查

### 步骤 3：摘要「上次做到哪」+ 取下一步
从工作笔记读（精简版、不要全文倒出来）：
- 「⏯️ 上次做到哪」段
- **下一步来源**：优先读「📋 阶段任务清单」里**未勾的 `[ ]` 项**（取前 1–2 条作建议）；
  老项目若没有该段，**回退**读「➡️ 下一步」段
- 「🕳️ 踩坑笔记」最近一条（只在跟下一步直接相关时提）

### 步骤 3.5：里程碑感知（读蓝图算时间）
读 CLAUDE.md 的「📈 项目阶段与里程碑」段（科研/论文等类型才有；没有就跳过）：
- 对照**今天日期**，定位当前阶段、找出**下一个里程碑及其日期**
- 算"距下一里程碑剩余 N 天"；已过期标 ⚠️ 逾期
- 这是研究类项目的全局节奏感，比 git 领先/落后更重要，报告时放前面

### 步骤 4：检查本地 git 状态
（用 PowerShell 工具执行）
```powershell
git status --short
```
- clean → 「本地工作区干净」
- 有未 commit 变动 → 列出，提醒「要继续还是放弃？」

### 步骤 5：检查远端
用 PowerShell 工具执行（整条一行，避免多行被拆散）。30 分钟内 fetch 过就跳过，呼应核心原则第 2 条：
```powershell
$fh = ".git\FETCH_HEAD"; if ((-not (Test-Path $fh)) -or ((Get-Item $fh).LastWriteTime -lt (Get-Date).AddMinutes(-30))) { git fetch origin }; "落后: " + (git rev-list HEAD..origin/master --count); "领先: " + (git rev-list origin/master..HEAD --count)
```
- BEHIND > 0 → 提醒「远端有 N 个新 commit，要 git pull 吗？」**不主动 pull**
- BEHIND = 0 → 「本地是最新状态」

### 步骤 6：报告 + 建议下一步
给结构化摘要：
```
📂 项目：<REPO_NAME>
📘 上次做到哪：<从工作笔记摘要 1-2 句>
🔧 本地 git：<clean / 有 N 个未 commit 变动>
🌐 远端：<最新 / 落后 N commits，建议 git pull>
➡️ 建议下一步：
   1. <从工作笔记「下一步」段第 1 项，或推断>
   2. <可选：第 2 项>

要从哪个方向开始？
```
等用户选方向，不要自己擅自继续。

## 不该做的事
- ❌ 主动 `git pull`（会覆盖用户本地未 commit 的变动）
- ❌ 主动修改工作笔记（那是 `/收工` 的事）
- ❌ 在没有工作笔记时强行新建一个（先问用户）
- ❌ 把工作笔记内容**全文倒出来**（要摘要、保持精简）

## 与 /收工 skill 的对偶关系

| 面向 | `/收工` | `/开工` |
|------|------|------|
| 主要动作 | 摘要今天做什么 | 摘要上次做什么 |
| 工作笔记 | **写入** | **读出** |
| Git | `add` + `commit` + `push` | `status` + `fetch`（不 pull） |
| 何时触发 | 结束对话前 | 新对话开头 |
| 对外副作用 | 推 GitHub、改工作笔记 | **无**（只读、只报告） |

**设计原则**：开工是「读」、收工是「写」。永不重叠、不冲突。
