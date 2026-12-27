# Scoop Bucket for AstraGram Desktop

<!-- 推送到 GitHub 并替换仓库名后，可取消下行注释启用状态徽章 -->
<!-- [![Tests](https://github.com/Noctyn/scoop-astragram/actions/workflows/ci.yml/badge.svg)](https://github.com/Noctyn/scoop-astragram/actions/workflows/ci.yml) [![Excavator](https://github.com/Noctyn/scoop-astragram/actions/workflows/excavator.yml/badge.svg)](https://github.com/Noctyn/scoop-astragram/actions/workflows/excavator.yml) -->

[AstraGram Desktop](https://github.com/Kindness-Net/AstraGram-Desktop) 的自动化 [Scoop](https://scoop.sh) bucket，支持 `x64` 与 `arm64`，每 4 小时通过 GitHub Actions（Excavator）自动检测新版本并同步 SHA-256 哈希。

## 包含应用

| Manifest | 说明 | 追踪通道 |
| --- | --- | --- |
| `astragram` | AstraGram Desktop 正式版 | GitHub Releases Latest（跳过 prerelease） |
| `astragram-beta` | AstraGram Desktop Beta 版 | GitHub Releases Prerelease |

## 安装与使用

将本仓库推送到 GitHub（例如 `https://github.com/Noctyn/scoop-astragram`）后：

```powershell
# 添加 bucket
scoop bucket add astragram https://github.com/Noctyn/scoop-astragram

# 安装正式版
scoop install astragram/astragram

# 或安装 Beta 版（可与正式版共存，各自独立 persist tdata）
scoop install astragram/astragram-beta

# 更新
scoop update astragram
```

## 特性说明

- **数据持久化**：通过 `persist: "tdata"` 将聊天记录与配置保存在 Scoop `persist` 目录，升级不丢失数据。
- **禁用内置自动更新**：`post_install` 会写入无 BOM 的 `externalupdater.d/scoop`，通过 AstraGram 自带的 `ComputeExternalUpdater()` 机制禁用启动时的内置更新检查，同时保留 `Updater.exe` 以便修改需重启的设置时正常重启。
- **自动更新哈希**：`autoupdate` 直接从 GitHub Release API (`releases/tags/v$version`) 读取各资产的 `digest`（SHA-256），无需在 CI 中下载约 90MB 的压缩包；即使上游 Release 数量超过 30 个也能正常工作。
- **命令行启动**：提供 `astragram` / `astragram-beta` 命令包装器（`.cmd`），在终端执行时自动脱离当前窗口启动。

## 推送到 GitHub 后的配置

1. 在仓库 `Settings` -> `Actions` -> `General` -> `Actions permissions` 中选择 `Allow all actions and reusable workflows`。
2. 在 `Workflow permissions` 中确认勾选 `Read and write permissions`（或依赖 workflow 中已声明的 `permissions: contents: write`）。
3. 如需修改默认上游仓库地址，请同步更新 `bin/auto-pr.ps1` 与本 `README.md` 中的仓库链接。
4. 可在仓库 Topics 中添加 `scoop-bucket`，以便被 `scoop.sh` 索引。

## 本地校验与更新

```powershell
# 检查新版本（不修改文件）
.\bin\checkver.ps1

# 检查并自动更新清单与 SHA-256
.\bin\checkver.ps1 -Update

# 格式化清单 JSON
.\bin\formatjson.ps1
```
