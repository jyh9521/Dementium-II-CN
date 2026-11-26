# 本地目录与生成物保留

## 2026-10-30 单一完整归档

当前工程由 20261024 精简归档与 20261029 增量归档合并恢复。新的完整 ZIP 包含全部源码历史、匹配字体与品牌输入、必要历史证据、当前安装器、旧版原件与新版源差分，不再依赖外部旧包。恢复和逐文件校验见 [完整归档](ARCHIVE_FULL_20261030.md)。

`build/original/` 继续固定为 26123896，历史恢复配方不可改绑；当前 26286386 原件由 `build/update-26286386/source-deltas/manifest.json` 恢复。当前中文完整构建保留在工作目录，归档保存其差分和身份以避免第二份大 ROM。SDK、安装试验副本和构建缓存不进入归档。下述旧归档流程保留历史含义。

## 2026-10-29 增量交付

新增归档按 20261024 归档逐文件比对，只打包新增或变更的源码、当前安装器、必要配方与验证证据；新版原版两文件以约 2.01 MiB 的差分保存，不再重复装入完整游戏。旧归档保持原样，恢复步骤见 [增量归档](ARCHIVE_INCREMENT_20261029.md)。本轮生成的 SDK、编译缓存、下载输入与安装/回滚测试副本在验证后清理，删除清单记录长度、哈希和恢复依据。

## 保留清单

- 源码、译文、补丁配方、字体现有身份及许可、品牌输入。
- `dist/Dementium-II-zh-CN-Setup.exe` 一份现有安装器；发布名别名与安装器 ZIP 可以按需复制或重新打包，不重新编译安装器。
- `build/full-zh-CN/` 当前输出，`build/original/` 一份支持版本原版基线。
- `build/archive/font-inputs/` 字体输入、安装器品牌图片、已提取旧版兼容稀疏配方。
- SDK、SDK 压缩包和编译缓存不归档；恢复构建时另行安装 [BUILDING.md](../BUILDING.md) 要求的工具链。
- 小型历史 EXE 夹具、差分、研究及验证日志。既有专项仍使用 `reader-input-fix/menu-patched.exe`、`menu-click-fix/modified.exe` 等文件。
- 人工审校资料移至 `build/archive/manual-review/`，唯一图片草稿与备注不删除、不提交原始游戏图片。

## 删除与恢复依据

重复完整 ROM、旧大安装器、旧大压缩包与已知编译缓存可以删除；不再给每次安装/回滚实验保存一整份游戏。每个删除文件记录相对路径、长度、SHA-256 与重建说明，清单保存在 `build/maintenance/deleted-files-*.json`。源文件快照及本轮精确证据在 `build/maintenance/release-cleanup/`；历史报告保持当时含义，生成路径不保证永久存在。重新实验时用保留原件、源码和历史配方生成副本，不为“备份”再次复制已清理的大文件。

```powershell
powershell -ExecutionPolicy Bypass -File tools/clean_generated.ps1
powershell -ExecutionPolicy Bypass -File tools/clean_generated.ps1 -Apply
```

清理器拒绝重解析点，核对目标位于 `build` 内或 `tools/tests` 的明确 Python 缓存目录，排除 Git 文件、原版/当前构建 EXE 和 ROM、归档输入和维护证据；SDK 可以重新安装，不保留在项目内。不触碰实际游戏安装、存档、Release、`dist` 或源码。

旧 Python 预览分发包已退出默认入口，工具仍保留作开发/差分回归；可按需重新生成，不保留过时成品冒充当前 Release。

## 2026-10-24 精简归档

保留两份不同用途的 ROM：原版重建输入与当前完整汉化输出。其余完整历史 ROM 先转成以原版为基线的精确稀疏差分并逐一重建校验；原路径、SHA-256 和恢复配方见 `build/maintenance/archive-20261024/rom-recovery.json`。

历史验证报告保留原始内容，不承诺报告中的测试副本永久存在。需要历史 ROM 时使用同目录 `ROLLBACK.sh --relative <清单内原相对路径> --output <新的输出文件>` 恢复到独立文件。编译缓存不做逐文件备份，按源码重建。

NAS 新增归档不覆盖已有 v1.0/v1.1 归档。归档内包括 Git 历史、源码和必要非 Git 输入、现有安装器、当前构建和关键验证证据，不包含 SDK 及编译缓存。字体在另一台 Windows 恢复时需先安装，再按 [BUILDING.md](../BUILDING.md) 重建。

安装器保持已发布版本；“行走晃动：轻微”修正已进入源码和本地游戏，但尚未更新现有安装器。归档不改变此状态。
