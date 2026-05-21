---
name: shutdown
description: 收工同步助手。当用户说「收工」、「结束了」、「准备换电脑」、「该同步的同步」、「先到这里」等任何要结束工作并进行三方同步的请求时，请一定要使用此技能。本技能会智能更新 Obsidian 工作笔记、git commit + push GitHub。
---

# 收工同步助手

对话结束前，把今天的工作完整保存到三个家：
- **SynologyDrive**：自动同步（不用管）
- **Obsidian 工作笔记**：智能更新「上次做到哪」+「最近变动记录」
- **GitHub**：commit + push 本 repo 变动

## 收工 SOP（依序执行）

### 步骤 1：盘点今天做了什么
从对话历史摘要：完成的文件、决策、踩到的新坑。

### 步骤 2：找到工作目录与工作笔记
- 当前工作目录：`$PWD`（或从对话上下文推断）
- Obsidian 工作笔记：`E:\SynologyDrive\2ndbrain\<同名文件夹>\工作笔记.md`
- 若 vault 没有对应文件夹 → 提醒用户，但仍进行 GitHub 同步

### 步骤 3：更新 Obsidian 工作笔记
- 「⏯️ 上次做到哪」段：最后动作、完成的文件、对话上下文
- 「🗓️ 最近变动记录」表格最后加一行：今天日期 + 摘要 + ✅✅✅
- 「🕳️ 踩坑笔记」：**显式自检本次有没有走弯路**（试了 A 不行、最后 B 才对；反直觉的约束；环境/工具的坑）。门槛——只记「未来可能重踩」的，一次性小反复不记，避免噪音。每条固定三行：
  - **现象**：发生了什么 / 错误信息原文
  - **根因**：为什么会这样
  - **规避**：下次怎么做才对
- **回扫「阶段任务清单」**：对照本次完成内容，把已完成项的 `[ ]` 改 `[x]` 并补一句完成依据。这是单一数据源纪律——更动记录与任务清单必须对齐，不能只追加流水账而漏勾清单。

### 步骤 4：Git commit + push
```powershell
Set-Location "<工作目录>"
git config windows.appendAtomically false
git add <今天改动的文件，不要 add .claude/>
git commit -m "<今天工作摘要的 commit message>"
git push origin <branch>
```

commit message 写法：
- 标题行：「动词 + 对象」
- 正文：3-5 条 bullet 描述变动 + 为什么

### 步骤 5：报告同步状态
给用户一个三勾表格：

| 平台 | 改动的文件 | 状态 |
|------|----------|------|
| SynologyDrive | ... | ✅（自动） |
| Obsidian | 工作笔记更新 | ✅ |
| GitHub | commit + push | ✅ |

## 不该做的事
- ❌ 对「没有实质进展」的对话也跑同步（例：用户只是问问题没改文件）
- ❌ 把 `.claude/settings.local.json`、`.claude/worktrees/` commit 进去
- ❌ commit message 写「更新」、「修改」这种没信息量的字
