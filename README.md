# Codex Backup

> 在 Windows 本机备份 Codex 项目与工作资料，并在需要时检查、恢复或离线迁移。

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) [![MIT](https://img.shields.io/badge/MIT-yellowgreen?style=flat-square)](LICENSE)


![项目封面](assets/portfolio-promo-2026-11-02/cover-zh.jpg)

英文封面与配图：[English cover](assets/portfolio-promo-2026-11-02/cover-en.jpg) · [English overview](assets/portfolio-promo-2026-11-02/overview-en.jpg)


[English](README.en.md) · [中文使用说明](docs/USER_GUIDE.zh-CN.md) · [离线恢复说明](docs/OFFLINE_RESTORE.zh-CN.md)

**换电脑前先看：** [在 ENHE 官网查看 Windows 换机与备份说明](https://www.enhe-tech.com.cn/software/codex?utm_source=github&utm_medium=referral&utm_campaign=codex_backup_7d)，了解哪些项目和工作资料值得保留、哪些登录状态不能迁移。开源安装包仍可从 [GitHub Releases](https://github.com/yangjing6213-dev/Codex-Backup/releases) 获取。

## 一、这个项目是什么？

Codex Backup 是一个独立的 Windows x64 本地优先 Codex 项目和数据备份、恢复和离线迁移工具。无需云端配置即可备份。0.1.15 修复异常退出后残留任务锁阻止备份的问题，并分别说明任务正在运行、锁访问失败和自动备份计划任务失败；项目内部链接备份和迁移页面布局修复继续保留。

它不是 OpenAI 或 ReHome 官方产品。云端默认关闭；OneDrive/rclone 只在用户完成配置并主动执行测试或上传时使用。“迁移并接入 Codex”的联网验证是独立选项，必须另行同意发送所选对话上下文，可能产生模型用量；关闭云端备份不等于禁止该验证联网。

## 二、先看效果
### 项目流程图（概念示意）

![项目流程概念示意](assets/portfolio-promo-2026-11-02/overview-zh.jpg)

> AI 概念插画：展示项目思路，不代表真实软件界面、运行数据或实际结果。

启动后应用会先读取已保存设置，自动尝试 Codex 数据位置，并显示项目与对话统计。之后在本机固定磁盘后台发现项目候选；无权限目录会安全跳过并汇总：

```text
Codex 数据位置：C:\Users\<用户>\.codex
本地备份目录：%LOCALAPPDATA%\ENHE\Codex Backup\backups
已发现项目：demo（.git、package.json）
对话：按 Codex sessions / archived_sessions 统计
云端备份：已关闭；本地备份不产生远端调用
```

候选项目只会展示并等待用户勾选，不会把整个磁盘内容自动纳入备份。路径字段旁的文件夹按钮会打开 Windows 原生选择窗口；取消不会改变原值。

项目页提供“扫描受限目录时申请管理员权限”选项。只有用户勾选并点击“以管理员权限重新扫描”时才会弹出 Windows UAC；普通扫描不会被中断。

## 三、适合谁用？

### 1、特别适合

- 使用 Codex、AI 编程工具或个人开发工作流，需要可检查的本地备份的人。
- 使用 Git、worktree、未提交修改和多个本地项目的人。
- 希望把对话、项目和交接资料一起离线保存，并在新设备上恢复的人。
- 需要简体中文/English、浅色/深色/跟随系统界面的 Windows 用户。

### 2、不适合

- 需要实时云端同步、多人协作或多云编排的人。
- 需要在没有人工确认的情况下覆盖现有项目或恢复目标的人。
- 需要官方 OpenAI 支持、账号恢复或真实会话续接保证的人。
- 需要 macOS、Linux 或未验证 Windows 版本安装包的人。

## 四、你会得到什么？

- 加密、去重、可校验的 restic 本地快照。
- 包含 Git、worktree、未提交修改、Codex 对话、索引、技能、插件和交接资料的完整备份载荷。
- 可在独立目录中检查和恢复的本地备份。
- 适用的 ReHome `.rehome` 离线迁移包。
- Windows x64 NSIS 安装包及 SHA-256 校验文件（在构建工具链可用时生成）。

## 五、它能帮你解决什么问题？

它把“资料备份”和“设备迁移”放在同一个本地优先工具中，减少对云端账号和网络的依赖；同时保留 Git/worktree 和未提交工作，降低 AI 编程项目交接时只备份成品文件而丢失上下文的风险。

### 从工作上下文到恢复后继续

以下图片按从准备备份到恢复后继续工作的顺序排列。恢复后能否继续原工作，还取决于目标设备环境和 Codex 当前状态。

#### 1. 携带工作上下文

<img src="docs/assets/codex-backup-value/01-carry-work-context.png" alt="携带工作上下文的插图" width="720">

#### 2. 确认备份范围

<img src="docs/assets/codex-backup-value/02-confirm-backup-scope.png" alt="确认项目与资料备份范围的插图" width="720">

#### 3. 加密保存并核验

<img src="docs/assets/codex-backup-value/03-save-and-verify.png" alt="加密保存并核验备份内容的插图" width="720">

#### 4. 恢复到新目录

<img src="docs/assets/codex-backup-value/04-restore-to-new-directory.png" alt="恢复到新目录且不改动原资料的插图" width="720">

#### 5. 重新接入并继续

<img src="docs/assets/codex-backup-value/05-reconnect-and-continue.png" alt="完成接入检查后继续工作的插图" width="720">

## 六、安装与快速开始

1. 前往 [GitHub Releases 安装包下载页](https://github.com/yangjing6213-dev/Codex-Backup/releases) 查看实际已发布版本。已发布的 v0.1.15 提供 [Windows x64 安装包](https://github.com/yangjing6213-dev/Codex-Backup/releases/download/v0.1.15/ENHE.Codex.Backup_0.1.15_x64-setup.exe) 和 [SHA-256 校验文件](https://github.com/yangjing6213-dev/Codex-Backup/releases/download/v0.1.15/ENHE.Codex.Backup_0.1.15_x64-setup.exe.sha256)。安装包未进行代码签名；安装前请核对 SHA-256 校验值。
2. 使用 PowerShell 计算安装包 SHA-256，并与校验文件比对。
3. 运行安装包，按 Windows 当前用户范围完成安装。
4. 首次启动后确认本机数据位置；云端保持关闭即可完成本地备份。

本地构建：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1
powershell -ExecutionPolicy Bypass -File .\scripts\verify.ps1
powershell -ExecutionPolicy Bypass -File .\scripts\package.ps1
```

## 七、如何使用？

1. 打开“项目”，点击“选择项目根目录”选择 `F:\Projects`，再点击“重新扫描”。结果按磁盘分组；“本次扫描发现”列出根目录直属文件夹，“已保存或手动目录”单独保留历史选择。核对项目文件夹名称和后台统计出的全部普通文件数量，再勾选需要备份的项目；“选择全部本次扫描项目”可一次纳入当前结果。
2. 打开“数据”，确认 Codex 数据位置；再到“设置”确认本地备份目录。点击字段旁的文件夹按钮即可选择路径。
3. 打开“备份与迁移”，填写恢复密码并开始本地备份。
4. 使用“刷新本地备份”查看快照，选择一个全新的恢复目标目录后恢复。
5. 需要计划任务时，启用当前用户计划任务并选择记住密码；密码只通过当前 Windows 用户 DPAPI 保护。

如果提示“已有备份或恢复正在运行”，请等待该任务结束后再试，不要删除任务锁文件。如果提示“无法访问备份任务锁”，按原因和技术详情检查应用数据目录权限、是否只读或被占用。有效的旧版残留锁会在确认原进程已退出后自动恢复；自动备份计划任务错误只影响计划任务设置，不应与上述错误混淆。

首次使用也可以打开“操作说明”，按流程图逐步完成上述操作。

## 八、项目工作流程

```text
读取配置 → 快速发现 Codex → 自动填充本地设置 →
后台扫描固定磁盘项目候选 → 汇总跳过的无权限目录 → 用户确认备份范围 →
restic 加密快照 → 校验/列出 → 独立目录恢复
```

迁移包使用单独的 ReHome 导出/导入入口。默认“仅恢复文件”不发送模型请求；“迁移并接入 Codex”需要关闭 Codex、检查恢复范围并单独同意联网验证。向导依次检查文件、所有计划迁移对话的 App Server 识别结果，再在一个用户选定对话的临时副本中发送固定验证消息，不向原对话发送测试消息。这不等于逐项验证全部历史、工具或原生窗口显示。

普通失败会在确认辅助进程已退出后尝试回滚；若无法确认进程结束，将停止数据库写入并保留材料供人工恢复。回滚不能撤销已经发生的联网处理或用量。“历史记录”可查看事务结果和处理建议。完整说明见 [使用指南](docs/USER_GUIDE.zh-CN.md)。

备份结果将可重建依赖、缓存和安全排除汇总为说明；数据完整性疑点显示警告，真实缺失的项目或文件仍保留缺失提示。恢复后依赖可能需要重新安装、Codex 需要重新登录，不承诺完全离线即可运行。

## 九、项目目录结构

```text
desktop/                    Tauri + React 桌面应用
desktop/src/                双语界面、设置、备份和迁移流程
desktop/src/App.tsx         主导航、项目扫描分组、操作说明和关于作者页面
desktop/src-tauri/src/      Rust 命令、发现、restic、恢复与迁移核心
desktop/src-tauri/resources/ 内置 restic/rclone 运行时
docs/                       规格、验收、兼容性、用户指南和验证证据
scripts/                    环境引导、验证、本地验收和打包脚本
tests/                      隔离测试与文档契约测试
```

## 十、注意事项与常见问题

- 完整备份不会照搬 ReHome 对 `.git` 的排除规则，会保留 Git 数据和相关 worktree 资料。
- 从 0.1.3 起，完整本地项目备份包含项目中所有可读取的普通文件，包括隐藏文件、依赖、构建产物、`.env`、私钥和 Token；Codex 数据位置仍独立排除已知登录凭据等高风险数据。敏感项目文件只进入加密的 restic 仓库，请使用独立强密码并禁止把恢复结果公开或提交到 GitHub。
- 自动项目扫描只读取目录元数据和项目标记，不读取无关源文件正文；跳过系统目录、依赖目录、构建缓存、网络盘和 OneDrive 同步目录。
- 扫描有明确上限并可取消；无权限目录只显示聚合数量，其他提示最多显示少量摘要；部分结果会标记为部分完成，不能当作完整全盘扫描。
- Windows 内部使用 `\\?\` 长路径形式是正常的；配置和界面会显示普通盘符或 UNC 形式。管理员扫描只有用户明确操作时才请求 UAC。
- 恢复目标和现有资料默认不覆盖；失败或冲突会保留记录并提供回滚边界。
- 不把恢复密码、Cookie、私钥、Token、`.env` 或真实个人资料提交到仓库。

## 十一、版本说明

当前版本：`0.1.15`。任务锁改为由正在运行的进程持有，进程退出后自动释放；不会因任务运行超过一天而删除正在使用的锁。有效的旧版残留锁会确认原进程状态后恢复。备份占用、锁访问和计划任务失败分别提供原因、处理建议与技术详情。项目内部链接备份和迁移页面防重叠修复继续保留。详见 [版本更新说明](CHANGELOG.md)。v0.1.15 已发布未签名 Windows x64 安装包及 SHA-256 文件，保留旧版本。实际检查与发布状态见 [STATUS](docs/STATUS.md)；真实 OneDrive、第二设备和真实会话续接仍未验证。

## 十二、相关项目

ReHome：本项目内置其适用的离线迁移能力，但完整本地备份额外保留 Git、worktree 和交接资料。

## 十三、关于作者

### 1、Enhe（恩禾）- 产品设计师 - 一人公司实践者 - AI Builder

![Enhe（恩禾）作者介绍](docs/assets/about-author.png)

用AI打造一个人公司。

- GitHub: [yangjing6213-dev](https://github.com/yangjing6213-dev)
- X/Twitter: [Amenenhe_ai](https://x.com/Amenenhe_ai)
- 网站：[www.enhe-tech.com.cn](https://www.enhe-tech.com.cn/)
- 微信：Hu-Amen
- 邮箱：amen.enhe@gmail.com

[恩禾 ENHE AI | AI工具、AI资讯、账号服务与技能课程](https://www.enhe-tech.com.cn/)

## 十四、继续探索

这个项目是我用 AI 搭建的个人生成系统里的一个工具。如果你也在用 AI 做内容、知识库、工作流或产品化，可以登录 [www.enhe-tech.com.cn](https://www.enhe-tech.com.cn/) 查看更多资料。
