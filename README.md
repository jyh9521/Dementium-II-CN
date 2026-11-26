# 《病房2》简体中文汉化

Dementium II（2026 Steam 版）的简体中文汉化补丁与可重建工具，包含文本、像素字库、图片文字、中文 F1 菜单及文档阅读体验修正。

## 支持版本与当前状态

当前补丁为 **v1.1.4**，适用于 **Steam 2026 版（AppID 5342930）**，支持已验证的 **build 26099941、26123896、26152271、26260428、26286386**；当前重建基线为 **26286386（EXE 版本字段仍为 1.0.4）**。

> [!IMPORTANT]
> **不适用于 2013 年的《Dementium II HD》，也不承诺通用所有版本。**

- 新增“近战准星”选项已纳入翻译，保留本次官方选项表和按钮条更新。安装器内部版本、窗口标题、界面页脚与交付文件名统一为 `1.1.4`；此前发布身份原样保留。
- 行走晃动的“反转”错误已修正为独立的“普通 / 轻微 / 关闭”，不改变实际设置与小地图，详见 [修正记录](docs/HEAD_BOB_RUNTIME_FIX.md)。
- v1.0已有完整通关记录；本次 1.0.4 适配尚无新版完整通关记录。离线验收与游戏内验收分别记录，见 [适配报告](docs/UPDATE_26286386.md)。

## 下载与安装

前往 **[GitHub Releases 发布列表](https://github.com/jyh9521/Dementium-II-CN/releases)** 下载最新版本安装器。

1. 准备好 Steam 版游戏并退出运行。
2. 运行 `Dementium-II-CN-v1.1.4.exe`，使用自动检测到的游戏路径；若未检测到，手动选择游戏目录中的 `rom.zar`。
3. 安装完成后，从 Steam 正常启动游戏。
4. 恢复原版时，在同一个安装器中选择恢复。安装期间请保留游戏目录里的 `cn-backup`；完整恢复并校验后，安装器会自动清理该目录。

> [!NOTE]
> 安装器为 Windows x64 自包含程序，**无需另装 Python 或 .NET**，不包含游戏本体，也不会修改游戏存档。支持带可信备份记录的旧汉化升级，详细步骤见 [安装与恢复](docs/INSTALLATION_GUIDE.md)。

## 汉化内容与特性

- **全面文本与图片汉化**：覆盖菜单、交互提示、字幕、文档及图片文字；专名、字母谜题、按键标识与不可辨认原画按清单保留。
- **像素字库与基线对齐**：正文与英文采用 Fusion Pixel 12px，章节中文采用 ChillBitmap 16px；补字按正文尺寸和基线生成。
- **长文阅读器滚动**：长文保留原分段，可用上下键、鼠标滚轮或右摇杆滚动阅读；短文与明信片保持独立排版。
- **原生中文 F1 菜单**：按 `F1` 打开原生中文菜单，支持鼠标、滚轮和键盘操作，包含可取消的持续选项与一次性操作按钮。

原图中不可辨认的微缩字样不作猜译，英文 LOGO 与公司名保留。更多操作说明见 [使用说明](docs/PLAYER_README.md)。

## 从源码重建

需要匹配的原版游戏、Python 3.11+ 及按哈希锁定的两套字体；构建图形安装器还需 .NET 10 SDK 与单独提供的品牌输入。完整输入与命令见 [BUILDING.md](BUILDING.md)。

```powershell
python -m pip install -r requirements.txt
python -X utf8 tools/build_locale.py --game "D:/Games/Dementium II Original"
```

输出位于 `build/full-zh-CN/`，安装器与压缩包生成至 `dist/`。构建工具不启动游戏。仓库只保存源码、结构化译文、补丁配方与文档，不提交完整游戏资源。

## 仓库结构与文档

| 路径 | 内容 |
| --- | --- |
| `locales/zh-CN/` | 结构化译文、字体及图片文字配置 |
| `tools/` | 提取、校验、字体、资源重建、差分与打包工具 |
| `installer/` | WPF 图形安装器与原生安装/恢复测试 |
| `tests/` | 合成资源测试与可选本地原生指令回放 |
| `assets/` | 游戏版本、发布身份与第三方许可记录 |
| `docs/` | 使用说明、技术调查、验收与历史记录 |
| `build/`、`dist/`、`work/` | 本地生成物与工作资料，Git 忽略 |

- [文档索引](docs/README.md) · [发布与验收状态](docs/STATUS.md)
- [构建说明](BUILDING.md) · [技术说明](TECHNICAL.md) · [技术陷阱](docs/PITFALLS.md)
- [翻译规范](TRANSLATING.md) · [术语表](GLOSSARY.md) · [更新日志](CHANGELOG.md)

## 来源与许可

感谢原游戏开发与发行团队，以及 Fusion Pixel、ChillBitmap、Pillow、fontTools 和 MaterialDesignInXamlToolkit 等项目的作者与贡献者。

项目自编工具采用 MIT 许可，原创译文采用 CC BY-SA 4.0 许可；字体及第三方组件各遵循自身许可。游戏原文和商业资源仍归原权利人所有。详见 [许可与来源](LICENSING.md) 及 [制作与致谢](CREDITS.md)。

## 维护规范

本项目已接入汉化基准 **2.1**；本次仅更新工程文档，不改变上述补丁版本、发布内容或验证状态。维护前请阅读 [AGENTS.md](AGENTS.md) 与 [迁移说明](docs/MIGRATION.md)，再按任务查阅 [工程规范](docs/LOCALIZATION_STANDARD.md)、[验收标准](docs/ACCEPTANCE.md)、[README 写作规范](docs/README_STANDARD.md) 和 [中文风格](locales/zh-CN/STYLE.md)。
