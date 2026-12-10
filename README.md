# rime-wanxiang-tools

本仓库是 [amzxyz/rime-wanxiang-data](https://github.com/amzxyz/rime-wanxiang-data) 的**最小化配套仓库**，只保留 macOS Intel (x86_64) 的自动构建工作流。

- **不包含**上游词库、源码、脚本（构建时由 CI 直接检出上游 tag `tool`）
- 仅保留最小文件：本说明、`.github/workflows/macos-intel.yml`、`.gitignore`

## 产物

GitHub Releases → `tool`：

- `wanxiang-tools-macos-x86_64.zip` — Intel Mac (x86_64)

Apple Silicon (arm64)、Android、Linux 产物由上游仓库发布。

## 自动构建

`.github/workflows/macos-intel.yml`：

- 每天北京时间 09:00、18:00 各检查一次上游 tag `tool`
- 上游提交未变化时自动跳过，避免重复发布
- 变化时在 `macos-15-intel` 上原生构建，`lipo` 校验 `x86_64` 后上传 Release
- 也可在 Actions 页面手动 `Run workflow`

## 使用

- 要求 **macOS 14 及以上**（PySide6 6.12 的最低系统要求）
- 如果提示“文件损坏”：
  `sudo xattr -rd com.apple.quarantine /path/to/wanxiang-tools`

## 注意

- Fork 仓库需要先在 Actions 页面启用工作流
- 定时任务只读取默认分支，且仓库 60 天无提交会被自动停用
