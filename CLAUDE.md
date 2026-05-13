# hospital-logistics-tools — 医院后勤工具总项目

## 对话开始时请先读
进度与最近更动都在 Obsidian:`2ndbrain/hospital-logistics-tools/工作笔记.md`

## 工作模式
- **加新工具**:对 Claude 说「我想做一个 XXX 工具」→ Claude 会建 `tools/<工具名>/` 子文件夹、引导我做
- **结束工作**:对 Claude 说「**收工**」→ 自动 commit + push + 更新 Obsidian 工作笔记
- **接续工作**:对 Claude 说「**开工**」或「读工作笔记、告诉我上次做到哪」

## 工作台 + 三个家
- 📋 同步盘工作台:`E:\SynologyDrive\项目\hospital-logistics-tools\`(Synology Drive 自动跨设备同步)
- 🐙 GitHub repo:`hanfulin/hospital-logistics-tools`(公开,网页的家)
- 📘 Obsidian 驾驶舱:`2ndbrain/hospital-logistics-tools/工作笔记.md`(想法的家)

## 用户身份
医院后勤管理人员。所有工具围绕**后勤管理场景**(设备巡检、台账登记、报修流程、值班排班等)。

## 工具清单
(之后加新工具时会自动更新)
- (尚无)

## 工作注意事项
- **隐私优先**:涉及患者信息一律不出现真实姓名、身份证号、住院号;涉及员工信息只用工号 + 科室代号
- **数据脱敏**:任何示例数据、测试数据均使用虚构信息,不要拿真实台账直接喂给 AI
- **API Key 不入库**:不要把密钥写死在 HTML 里;`.claude/` 已在 `.gitignore` 排除,绝不上传
- **commit 信息**写清楚做了什么 + 为什么,不要写「更新」「修改」这种没信息的字
- 收工前说「收工」让 Claude 同步三方
- 所有对话与输出一律简体中文 + 大陆用词
