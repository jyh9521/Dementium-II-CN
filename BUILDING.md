# 从源码重建

> [!NOTE]
> 共享构建要求见 [构建规范](docs/BUILD_STANDARD.md)、[安装与恢复](docs/INSTALLATION_STANDARD.md) 和 [验收标准](docs/ACCEPTANCE.md)。本页保留本作实际输入、命令与历史结果；规范迁移未重建游戏产物。

当前构建入口统一维护于本页，历史红/绿/回滚命令见 [构建回归专项记录](docs/history/BUILD_REGRESSIONS.md)。

## 输入与依赖

- **运行环境**：Windows、Python 3.11+，依赖版本固定于 `requirements.txt`。
- **原版游戏**：Steam 2026 版（AppID 5342930、build 26286386）的干净原版目录，SHA-256 见 `assets/supported-build.json`。不要将已汉化目录作为原版输入。
- **字库文件**：系统或当前账户的 Fonts 目录中的 `fusion-pixel-12px-proportional-zh_hans.ttf` 与 `ChillBitmap_16px.ttf`；身份固定于 `locales/zh-CN/font-profile.json`，字体发现不会自动下载或安装字体。
- **GUI 安装器**：另需 .NET 10 SDK 及 `installer/branding/logo.png`、`app.ico`，输入 SHA 见 `installer/branding-inputs.json`。完整品牌图片不随源码分发，详见 [安装器说明](docs/GUI_INSTALLER.md)。

## 旧版兼容配方与品牌输入

v1.1 保留已验证 build 26099941 的稀疏原生配方，资源采用新版字体。先下载 [原 v1.0 安装器](https://github.com/jyh9521/Dementium-II-CN/releases/download/v1.0/Dementium-II-CN-v1.0.exe)，校验并只读提取（不执行旧安装器）：

```powershell
python -X utf8 tools/import_legacy_installer.py --installer "D:/Downloads/Dementium-II-CN-v1.0.exe"
```

1.1.1 仅更新两个物品术语及安装器版本。旧 build 26099941 的菜单也需要从该版本原版 EXE 重建，避免沿用旧名称；原版 EXE 身份见 `assets/supported-builds/26099941.json`。完成上面的 v1.0 配方提取后执行：

```powershell
python -X utf8 tools/build_compatibility.py --executable "D:/Games/Dementium II 26099941/Dementium II.exe" --build-id 26099941 --output build/installer/compatibility-v1.1.1/resource-patches.gz
```

提取需要 7-Zip/NanaZip 与 `python -m pip install dnfile==0.18.0`，不运行旧安装器。后续 GUI 构建使用 .NET 10 SDK；设置 `DOTNET_EXE` 可选择 SDK。提取输入和稀疏配方哈希分别由 `assets/releases/v1.0.json` 与 `assets/compatibility-payloads.json` 约束；配方不包含完整游戏文件。干净旧版基线仍可另行重建；缺少该配方时安装器构建停止，不生成虚假的旧版支持说明。

## 完整构建

在仓库根目录执行，将示例路径换成已核对的原版目录：

```powershell
python -m pip install -r requirements.txt
python -X utf8 tools/font_pipeline.py
python -X utf8 tools/build_locale.py --game "D:/Games/Dementium II Original"
```

- `build/full-zh-CN/` 包含重建的 EXE/ROM、稀疏差分、逻辑译文、运行文本与审计报告。构建不修改原版输入与实际 Steam 安装，不执行游戏。
- 自动门禁覆盖 677 条文本、控制码、记录结构、全包图片允许区域、正文补字尺寸/基线、VFS 双索引与受守卫的原生补丁。
- `capacity_bytes=null` 表示容量未知，不表示无限制。

## 测试与安装器

```powershell
$env:DEMENTIUM_MODIFIED_EXE = (Resolve-Path "build/full-zh-CN/Dementium II.exe").Path
$env:DEMENTIUM_UI_TEST_EXE = $env:DEMENTIUM_MODIFIED_EXE
$env:DEMENTIUM_PREVIEW_ROM = (Resolve-Path "build/full-zh-CN/rom.zar").Path
python -X utf8 -m unittest discover -s tests -q

# 按实际 SDK 路径设置，或使用 build/toolchain/dotnet/dotnet.exe 默认位置。
$env:DOTNET_EXE = "D:/Tools/dotnet/dotnet.exe"
python -X utf8 tools/build_installer.py
python -X utf8 tools/package_installer.py
python -X utf8 tools/verify_installer.py --game "D:/Games/Dementium II Original"
```

- 默认安装器为 `dist/Dementium-II-zh-CN-Setup.exe`，ZIP 为 `dist/Dementium-II-zh-CN-Installer.zip`。
- 本次交付附件名为 `Dementium-II-CN-v1.1.4.exe`，通过发布页手动上传；旧发布身份保留于 `assets/releases/v1.0.json`。
- 验证脚本显式绑定当前 EXE/ROM，检查真实文件副本安装、幂等、升级、恢复、Steam 只读检测、自包含界面与隔离回滚，不启动游戏、不改存档。
- 合成测试不需要游戏资产；完整 PE/ROM 回放还需本地原版与构建输出。历史专项的小型 EXE 夹具见 [保留策略](docs/BUILD_STORAGE.md)。

## 重现与发布

- 文本和 JSON 固定 LF，ZIP 成员顺序及时间戳固定。`source-inputs.json` 与 `release-manifest.json` 记录输入及生成物身份；资源/差分复现与不同 SDK 下安装器 PE 复现分别判断。
- 版本由 `assets/release-policy.json` 约束，本次为 `1.1.4`，编译前校验程序集版本、窗口标题与界面页脚一致；`current_release` 绑定当前交付身份，不覆盖历史 v1.1.3 记录。
- 源码不含完整游戏、字体、品牌输入及 SDK。当前通关结论属于 [已发布产物](docs/STATUS.md)，新改动须按实际范围验证。

## 本地清理

```powershell
powershell -ExecutionPolicy Bypass -File tools/clean_generated.ps1
powershell -ExecutionPolicy Bypass -File tools/clean_generated.ps1 -Apply
```

保留当前输出、一个原版基线、源码、品牌输入、小型回归夹具及证据；删除可重新安装的 SDK、重复大副本和编译缓存，详见 [BUILD_STORAGE.md](docs/BUILD_STORAGE.md)。

## 历史与当前版本适配记录

### 游戏 1.0.3 历史适配（build 26152271）

该阶段基线为 build 26152271，保留 26099941、26123896 版本身份与独立原生地址配方。新 ROM 必须从当前原版重建，禁止用旧汉化整包覆盖新版地图。适配差异与验证见 [UPDATE_26152271.md](docs/UPDATE_26152271.md)。

26123896 兼容配方在当前资源构建完成后重建（先完成 26099941 配方）；原版 EXE 身份与旧版固定文本配方分别位于 `assets/supported-builds/26123896.json` 和 `locales/zh-CN/builds/26123896-executable-text.json`：

```powershell
python -X utf8 tools/build_compatibility.py --executable "D:/Games/Dementium II 26123896/Dementium II.exe" --build-id 26123896 --resource-build build/full-zh-CN --output build/installer/compatibility-26123896/resource-patches.gz
```

兼容配方只读输入，按完整哈希及原字节受守卫重建；生成身份须与 `assets/compatibility-payloads.json` 一致。

### 游戏 1.0.4 历史适配（build 26260428）

该阶段基线为 build 26260428。26152271 独立配方来自按完整 SHA-256 校验的已发布 v1.1.2 安装器，保留全部三版旧 EXE 配方。新原版资源从当前 Steam 目录重建，未改成员与新原版逐字节比较。详见 [UPDATE_26260428.md](docs/UPDATE_26260428.md)。

安装器源码固定 `CETCompat=false`，延续此前兼容版的启动处理；构建后再次检查成品 PE 标记，并执行自包含界面预览。系统设置与游戏 EXE 的安全标记不受此构建选项影响。

### Steam build 26286386 适配（当前基线）

当前基线为 build 26286386，EXE 版本字段仍为 1.0.4。选项表从 48 行变为 49 行，新增“近战准星”；原生配方、容量检查及回放按本次输入独立验证。四版旧 EXE 稀疏配方保留。适配见 [UPDATE_26286386.md](docs/UPDATE_26286386.md)，独立归档恢复见 [ARCHIVE_FULL_20261030.md](docs/ARCHIVE_FULL_20261030.md)。
