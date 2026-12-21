# Novel Analyzer · 官方发布与下载

本仓库只用于发布 **Novel Analyzer** 的正式版本安装包与更新清单，不包含源代码。

当前最新版本：**[v0.6.0 · 改头换面](https://github.com/sjsjnsksk/-novel-analyzer-releases/releases/tag/v0.6.0)**（Windows 10 / 11 64 位）

## 下载

请前往 **[Releases 最新版本](https://github.com/sjsjnsksk/-novel-analyzer-releases/releases/latest)** 下载：

| 文件 | 说明 |
| --- | --- |
| `NovelAnalyzer-Windows-x64-v0.6.0.zip` | 桌面版安装包（单文件 exe，解压即用，约 33 MB） |
| `SHA256SUMS.txt` | 下载后请核对 SHA-256 |
| `version.json` | 自动更新清单（Ed25519 签名，供新版客户端检查更新与校验安装包） |

- **免安装**：解压后双击 `NovelAnalyzer.exe` 即可；压缩包内的 `install.bat` 可一键复制到 `%LOCALAPPDATA%\Programs\NovelAnalyzer` 并创建开始菜单 / 桌面快捷方式，`uninstall.bat` 用于卸载（不会删除用户数据）。
- **运行环境**：Windows 10 / 11（64 位），使用系统自带 WebView2，无需安装 Python 或其他依赖。
- **AI 模型**：在「维护 → 模型与 API」中配置自己的 OpenAI 兼容接口（如 DeepSeek，也可接入 Ollama 等本地模型）；未配置时可开启模拟模式体验完整流程。
- **数据位置**：保存在本机 `%LOCALAPPDATA%\NovelAnalyzer`（`data\state.db`、`data\backups\`、`logs\app.log`）；在 exe 同目录放一个空的 `portable.txt` 可切换为便携模式（数据存到同目录 `NovelAnalyzerData\`）。

**只从本仓库 Releases 页面下载**，谨防他人二次打包篡改。

## v0.6.0 主要能力

- **完整创作工作台**：书库 → 灵光 → 规划 → 写作 → 分析 → 审阅 → 世界观 → 发布，统一「纸墨书房 × 克制液态玻璃」设计语言与滑动胶囊导航。
- **灵光（Spark）灵感仓库**：人物 / 势力 / 宝物 / 地点 / 功法 / 剧情抽卡、剧情抽奖、命名工坊、我的收藏与灵感碎片，可按当前作品适配并一键应用到台账或剧情图谱。
- **纸墨写作台**：6 种纸张（素面纸 / 横线 / 方格 / 稿纸 / 信笺 / 牛皮纸）、字体 / 字号 / 行距 / 页宽 / 缩进与选区级加粗 / 斜体 / 下划线 / 高亮，正文始终为纯文本不影响导出；内置 TTS 朗读（按段 / 全文 / 只读对话 / 码字复述、系统音色与 Piper 离线语音包）。
- **分析与世界观**：AI 提取人物、关系、势力、伏笔、物品、地点、时间线、实力与信息边界，结果先进入待确认队列，由你人工确认后才写入台账；支持关系图谱、时间线、实力报告、剧情规划（分支走向）、大纲搭建与逻辑检测。
- **审阅与发布**：待确认审阅与批量写入、历史撤销 / 重做、章节版本与差异恢复、导出 TXT / Markdown / DOCX / EPUB / Obsidian / AI 写作素材包。
- **性能与稳定性**：高质感 / 均衡 / 流畅优先三档性能模式，写入与恢复前自动备份，所有数据保存在本机、可备份可迁移。

完整更新内容见各版本 [Releases](https://github.com/sjsjnsksk/-novel-analyzer-releases/releases) 发布说明。

## 升级与数据

- 新版本会在 Releases 页面发布。手动升级：关闭旧程序，下载新版压缩包并用新的 `NovelAnalyzer.exe` 替换旧 exe 即可。
- 小说、台账、提示词版本、设置与备份都保存在 `%LOCALAPPDATA%\NovelAnalyzer`（便携模式为 exe 同目录的 `NovelAnalyzerData`），升级程序不会改动这些数据。
- 新版桌面端支持在「维护 → 关于与更新」中检查更新：校验更新清单的 Ed25519 签名与安装包 SHA-256，安装前自动备份数据库，替换失败会自动回滚。

## 校验与安全

- 每个版本同时提供 `SHA256SUMS.txt`，可用 `certutil -hashfile <文件名> SHA256`（命令提示符）或 `Get-FileHash <文件名> -Algorithm SHA256`（PowerShell）核对。
- 如发现非本仓库发布的二次打包版本，请勿运行；欢迎通过下方邮箱反馈。

## 关于

Novel Analyzer 是一款本地优先的 AI 长篇小说创作工作台：程序负责切章、索引、台账合并、图谱布局、备份与导出等确定性工作，AI 只负责语义提取与建议，所有写入正式台账的改动都由作者人工确认，危险操作前自动备份、可撤销可恢复。所有小说与分析数据保存在用户本机。

- 作者：周烜
- 联系邮箱：3489623274@qq.com
- 版权声明：© 2026 周烜 · 保留所有权利
- 许可：免费使用（闭源）；禁止反编译、二次打包或去除署名后分发
