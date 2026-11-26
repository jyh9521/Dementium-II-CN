# 本地目录整理记录

## 2026-10-21 归档与源码清理

- 初始检查源码、构建与 Git 状态，将既有字库和明信片成果提交推送为 `c5e644a`。
- 历史重复构建 `baseline`、`clean-checkout`、`fixed-smoke`、`latin-original-baseline`、`package-test`、`probes`、`rollback`、`rollback-shell`、`runtime` 已移入忽略的 `build/archive`。
- 归档使用已验证工作区内的明确源/目标路径；不移动 Steam 原件、存档、证据或当前验收副本。
- 冗余空占位 `.gitkeep` 已移除，源码只保留实际工具、翻译、测试和文档。
- 当前默认全文入口为 `build/full-zh-CN`，当前包为 `dist/Dementium-II-zh-CN-preview.zip`。
- 旧最小实验、原中文副本和明信片修复版按可回滚依据保留。
- 历史资料为可恢复归档，不声称已物理删除或释放同等磁盘空间。移动清单位于 `build/cleanup-archive.json`。
- 当时未提交 `build`、`dist`、游戏二进制/PNG、字体缓存、`AGENTS.md` 或内部 `LOCALIZATION_STANDARD.md`。2026-11-17 规范迁移后，共享 `AGENTS.md` 与标准纳入版本管理；其他忽略边界保留。
- 完成后把旧 `technical-probe.zip` 与空 `src` 目录移至 `build/archive/final-cleanup`；`dist` 仅保留当前全文差分包，最终移动明细为 `build/final-cleanup.json`。

## 2026-10-22 发布后整理

- 已发布附件与本地验证安装器同 SHA-256，保持 `v1.0` 标签、原附件及安装器 `1.0.0` 版本。
- 删除 809 个重复生成文件，共 8,712,987,477 字节（约 8.1 GiB），包括旧 ROM 副本、旧大安装包及编译缓存；完整 ROM 只保留当前输出与一个原版基线。
- 当前安装器 EXE/ZIP、提取 SDK、品牌输入、译文、源码、小型 EXE 夹具及原始证据保留，逐项核对哈希。
- 人工审校资料归档至 `build/archive/manual-review`，未删除唯一审校资料；移除过时 Python 预览分发 ZIP，开发工具仍在。
- 删除未填写的通用文档模板，保留真实项目知识及历史回归；README 改为安装入口，验收状态统一到 [STATUS.md](STATUS.md)。
- 本轮删除清单记录各文件 SHA-256 与重建依据，保存在忽略的 `build/maintenance`；源码快照可在隔离目录逐字节恢复。

当前保留策略见 [BUILD_STORAGE.md](BUILD_STORAGE.md)。以上实际删除与此前仅移动归档的整理分开计量。
