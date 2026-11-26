# Material Design 自包含差分安装器

> [!NOTE]
> 当前发布与通关状态见 [STATUS.md](STATUS.md)。本页保存安装器实现与各开发阶段验证记录，旧测试计数及待实机表述保留当时含义。

## 安装入口

`dist/Dementium-II-zh-CN-Setup.exe` 是 Windows x64 单文件，内置 .NET 10.0.13 / WPF 和 MaterialDesignThemes 5.3.2。安装器运行无需另装 Python、.NET、WebView2，也不在启动时下载运行依赖。主程序增加内置运行时后体积高于旧版约 1.2 MB，但仍不包含约 579 MB 的完整游戏归档。目标系统为 Windows 10 1809 及以上 / Windows 11；仅当前 Windows 主机实际执行验证，不宣称所有系统通过。

- 选择 `rom.zar` → 确认安装。可选检查资源；归档仍按资源内容匹配，程序包含 5 个菜单词及 F1 原生菜单改动。v1.1 支持已验证 build 26099941 / 26123896，其他版本必须通过尺寸、修改字节、PE 头及非资源节特征检查，失配在写入前停止。新版原生地址配置见 [NATIVE_BUILD_26123896.md](NATIVE_BUILD_26123896.md)，原生代码、中文字体及升级事务见 [NATIVE_CHEAT_MENU.md](NATIVE_CHEAT_MENU.md)。
- 资源级备份放在游戏根目录 `cn-backup/rom.zar`、`cn-backup/Dementium II.exe`，文件名不变；`resource-state.json` 记录恢复身份。全部文件恢复并校验成功后删除整个备份目录；失败时保留备份。
- 手工选择路径仍可用，自动检测不写文件、不安装、不启动游戏。

## Steam 自动检测（已验证实现）

1. 读取 HKCU/HKLM 的 32/64 位 `Software\Valve\Steam` 中 `SteamPath` / `InstallPath`；检查系统程序目录作为补充。
2. 读取每个 Steam 根下的 `steamapps/libraryfolders.vdf`，支持现代嵌套 `path` 和旧式数字路径字段。
3. 扫描这些库的 `steamapps/appmanifest_5342930.acf`，核对 `appid`。
4. 使用清单中的 `installdir`，而非假定目录必须叫 `Dementium II`；拒绝绝对路径或目录穿越。
5. 只有 `rom.zar` 及同目录 EXE 都存在才填入候选；多份安装在日志列出，可手动选择。
6. 缺失库、损坏清单、访问失败跳过；不进行全盘扫描、不依赖 Steam 当前运行。

磁盘挂载丢失、注册位置和库配置同时缺失或权限阻止读取时需要浏览选择；不保证每种非标准安装均能检测。此机正规 Steam 安装路径已实际只读检测到。包含中文/空格库、旧格式、错误 AppID、穿越和文件缺失的合成回归。

## 界面设计

- 使用真正的 MaterialDesignInXamlToolkit，而不是 WinForms 仿色按钮。
- Material Design 3 主题、统一圆角/表面/字体/输入框、按钮 Ripple 状态、DialogHost 确认动画、240–280 ms 入场动画。
- 中央中文 LOGO、固定图标；不显示 EXE 选项、额外底部说明和线性进度条。
- 底部左侧仅版本信息，Steam 链接到指定商店；右侧伯翎飞云链接到指定博客。
- 后台任务更新状态和日志，操作期间禁用路径与按钮、禁止中途关闭；不修改游戏菜单 LOGO。

## 源码与构建

- `installer/InstallerEngine.cs`：哈希、差分、备份、临时文件、双组件事务恢复
- `installer/SteamLocator.cs`：Steam 注册位置和 KeyValues 清单读取
- `installer/MaterialWindow.xaml` / `.xaml.cs`：WPF Material 界面与动画
- `installer/Installer.csproj` / `Installer.lock.json`：固定工具包和运行时版本
- `installer/licenses/`：第三方许可，随 EXE/ZIP 分发

开发端需 .NET 10 SDK（本次 `10.0.402`）、Python 和现有归档构建依赖；安装端无需这些工具。品牌输入单独提供，位于忽略目录 `installer/branding/logo.png` 和 `app.ico`，身份记于 `branding-inputs.json`。图标由既有 256×256 PNG 原字节包装为 ICO，LOGO 保持原 PNG，不重绘、不猜字。为避免提交原版封面图片，这两个完整品牌资产不进入 Git；重新构建须提供相同输入。设置环境变量 `DOTNET_EXE` 指向 SDK 的 `dotnet.exe`，或使用本地 `build/toolchain/dotnet/dotnet.exe`。

```powershell
python -X utf8 tools/build_locale.py --game "原版游戏目录"
python -X utf8 tools/build_installer.py
& $env:DOTNET_EXE build/installer/tests/net10.0-windows10.0.17763.0/InstallerTests.dll build/installer-material-tests
& $env:DOTNET_EXE build/installer/tests/net10.0-windows10.0.17763.0/InstallerTests.dll --real "原版游戏目录" "尚不存在的副本目录"
python -X utf8 tools/package_installer.py
python -X utf8 tools/verify_installer.py --game "原版游戏目录"
```

项目差分需原版文件参与；41 张已确认图片仍由源依赖的像素差分重建，26 张受保护原图和游戏英文 LOGO 保留。JSON/GZip/ZIP 规范化；记录 SDK、依赖锁定和输入 SHA，不将所有 SDK/平台差异下 PE 同哈希作为承诺。

## 验证与边界

- 53 项 C# 测试（31 项既有归档/定位 + 22 项资源级兼容/恢复）、120 项 Python 测试，以及真实归档/EXE 副本安装和逐字节恢复。
- 单文件在无有效 `DOTNET_ROOT`、禁用多级运行时查找、无可用 HTTP 代理的条件下离线渲染。
- 预览检查 Material Ripple 模板、入场动画状态变化、可见进度条/复选框移除，含最小窗口与 2 倍栅格渲染。
- 这不等同在所有 Windows 版本、DPI、系统策略上的测试；动态效果遵循 WPF/系统渲染条件。确切命令、输入、stdout、exit 与产物 SHA 记录于 `build/installer/VERIFICATION.txt`。
- 系统临时目录须可写，单文件启动会解包原生运行库；这不是系统安装依赖。
- 未知原始哈希、损坏/缺失备份拒绝覆盖；确认前不启动游戏，不写系统配置。跨文件提交有失败恢复，但不宣称断电下跨文件原子事务；下一次支持检测并恢复混合状态。

参考：[MaterialDesignInXamlToolkit](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit/tree/v5.3.2)、[.NET 单文件自包含发布](https://learn.microsoft.com/en-us/dotnet/core/deploying/single-file/overview)、[.NET Windows 平台](https://learn.microsoft.com/en-us/dotnet/core/install/windows)。

## 原版基线更新：26099941（2026-10-21）

- 原安装器基于旧 Steam build 26091059；本次使用的 Steam 安装清单为 26099941，depot `5342931` manifest `2467892649090529485`。
- 新 ROM SHA-256：`97618c6f7935e1214f00c7c35f9f45689d898328f51f1024a054850027657e33`，579,234,304 字节。
- 新 EXE SHA-256：`ea68364b72c7c1ef5b84d24990ddcab6090eedff752736d3ef3c634733351e56`，5,522,944 字节。
- 两归档同为 3471 成员，文本提取结果完全相同，仅 `TEX/SETTINGS.TSV` 第 391 字节由 `0x33` 变为 `0x31`；重新构建保留该新版资源，不套回旧文件。
- 5 个 EXE 槽重新核对 `.rdata` 位置和完整零填充。`HI-RES CRT` 新槽只有 12 字节，不能沿用旧 16 字节槽覆盖后面的数字 `1`。
- 已保留旧基线元数据于 `assets/supported-builds/26091059.json`，旧构建在忽略的 `build/archive` 中；该精确差分作为构建参考；后续资源级安装器不把此整包哈希作为安装版本白名单。
- 界面版本标签及报错改由 locale 设置读取，构建时强制与 `supported-build.json` 一致，防止再次显示旧 build。
- 验证包含指定实际安装路径的只读 Inspect、真实文件副本安装/恢复和新版 TSV 字节保留；实际安装路径从未执行安装或游戏。

## 原资源级安装模式（1.0.0 设计记录）

以下是不包含原生作弊菜单的旧载荷设计。1.0.0 保留归档按成员匹配，并对原生菜单 EXE 使用精确身份、代码字节和追加段校验；新旧载荷分开处理，旧模式不再代表完整包的程序部分。

UI 使用 `ResourceEngine`，而非旧 Engine 的固定整包差分入口。构建参考仍锁定受审计输入，以确保翻译来源和再现性。运行端不限制 build / 整包哈希 / 整文件大小；SHA 仅用于被改资源匹配、备份/安装记录完整性和并发修改检测。

- `tools/build_resource_payload.py` 从审定归档构建源依赖的成员内差分，不分发完整归档或完整原版贴图。
- `installer/ResourceEngine.cs` 动态解析当前 ZAR 名称/TOC；只替换待汉化成员，按实际 EOF 追加，更新当前 `~INDEX` 尺寸，保留不相关更新。
- EXE 扫描实际 `.rdata` 范围，匹配完整原文/译文及 NUL 字节槽，要求唯一且范围不重叠；不使用配方中的 offset 和完整 EXE 身份。
- 所有待改资源必须是已知原文资源或本补丁输出；实际文本/字体结构变化时报告资源名，不以猜测写入。
- 完整备份保留游戏文件原名，放在 `cn-backup`；旧版 `resource-state.json` 先记录计划输出；1.0.0 改为双文件提交成功后再提交记录，异常时恢复文件和旧记录。
- 恢复校验成功后删除备份目录；之后游戏更新为新原版时可创建新备份。安装后文件被其他程序再次修改时不静默恢复旧文件。
- 可选资源检查；检测到路径后可直接安装。恢复按钮仍要求备份目录存在。

旧 Engine / 固定差分保留供 CLI 和精确参考/回归测试，不是新 GUI 的版本门禁。旧安装器到资源级版本只有已知安装输出和可信旧备份可以自动接纳，不将无来源的已汉化文件当原件备份。

```powershell
python -X utf8 tools/verify_installer.py --game "已核对的26099941原版目录"
```

此验证分别运行精确参考、资源级当前版、不同全包哈希/EXE 偏移的旧版及合成变化，逐字节恢复各自原件，不启动游戏。

1.0.0 中文菜单为 86 项 / 278 字形，F1、输入隔离、生命和弹药经过隔离机器码回放。原版副本真实安装/恢复与 71 项安装器测试通过；旧版升级失败时同时恢复原文件及记录。真实游戏窗口不由验证脚本自动启动。旧命令的 `--older-game` 交叉版本 EXE 测试仅适用于历史纯文字槽载荷，不适用于含原生代码的完整包。

## 备份目录生命周期（1.0.0 修订）

- 新备份使用原文件名 `cn-backup/rom.zar` 和 `cn-backup/Dementium II.exe`，不添加哈希或 original 前缀。
- 检查操作保持只读；操作时验证并迁移旧 `.dementium-locale` 记录与原件。迁移完成后清理旧目录。
- 双文件事务、落盘哈希和锁释放全部完成后才清理备份目录。恢复失败保留备份与原安装状态，支持重试。
- 仅恢复归档而 EXE 仍汉化时保留目录；完整恢复后删除目录及其安装记录、临时残留。存档、设置和其他目录不变。
- 目录链接与冲突备份触发错误并保留现场，不沿链接递归删除。
