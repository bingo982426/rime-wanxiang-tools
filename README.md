# rime-wanxiang-tools

[![Build macOS Intel](https://github.com/bingo982426/rime-wanxiang-tools/actions/workflows/macos-intel.yml/badge.svg)](https://github.com/bingo982426/rime-wanxiang-tools/actions/workflows/macos-intel.yml)

本仓库是 [amzxyz/rime-wanxiang-data](https://github.com/amzxyz/rime-wanxiang-data) 的**最小化配套仓库**，只保留 macOS Intel (x86_64) 的自动构建工作流。

- **不包含**上游词库、源码、脚本（构建时由 CI 直接检出上游 tag `tool`）
- 仅保留最小文件：本说明、`.github/workflows/macos-intel.yml`、`.github/workflows/watch-upstream.yml`、`.gitignore`

## 产物

GitHub Releases → `tool`：

- `wanxiang-tools-macos-x86_64.zip` — Intel Mac (x86_64)

Apple Silicon (arm64)、Android、Linux 产物由上游仓库发布。

## 自动构建

`.github/workflows/macos-intel.yml`：

- 每天北京时间 09:00、18:00 各检查一次上游 tag `tool`（兜底）
- 上游提交未变化时自动跳过，避免重复发布
- 变化时在 `macos-15-intel` 上原生构建，`lipo` 校验 `x86_64` 后上传 Release
- 也可在 Actions 页面手动 `Run workflow`

### 上游发布后立即触发

`.github/workflows/watch-upstream.yml` 每 30 分钟检查上游 tag `tool`：

1. 比较上游最新提交与 Release 中 `build-info.json` 记录的提交
2. 发现新提交且没有正在运行的构建时，通过 `repository_dispatch` 触发 `macos-intel.yml`

GitHub 的 `workflow_run` 只能监听**本仓库**的工作流，无法跨仓库监听上游发布，所以这里采用「轮询上游 tag + `repository_dispatch`」的方式，通常在上游发布后半小时内完成构建。

## 使用

- 要求 **macOS 14 及以上**（PySide6 6.12 的最低系统要求）
- 如果提示“文件损坏”：
  `sudo xattr -rd com.apple.quarantine /path/to/wanxiang-tools`

## 注意

- Fork 仓库需要先在 Actions 页面启用工作流
- 定时任务只读取默认分支，且仓库 60 天无提交会被自动停用
