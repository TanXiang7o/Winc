# Winc macOS 原生多项目顶部标签页（Fork 说明）

本分支基于官方 **[DEEIX-AI/Winc](https://github.com/DEEIX-AI/Winc)** 的 `main` 稳定发布分支维护，增量支持 **macOS 原生多项目顶部 Tab 切换（AppKit `NSWindowTabGroup`）**，遵循原项目 `GPL-3.0-or-later` 协议。多项目标签页实现参考并适配自社区分支 [reedzhen/Winc](https://github.com/reedzhen/Winc)，已适配到官方 `v0.4.0` 并补齐了 `v0.4.0` 的命令面板拼音检索、独立窗口会话缓存及多标签模式下的外部拖放坐标转换。

---

## 包含功能

- **多项目原生顶部 Tab**：每个项目保留完全独立的文件树、编辑/Diff 标签、Git 面板、LSP 和终端。
- **「窗口」菜单新增**：`合并所有窗口`、`将标签页移到新窗口`、`显示上一个标签页`、`显示下一个标签页`。
- **「文件」菜单与命令面板新增**：`在新项目标签中打开目录…`；打开新目录弹窗新增「新项目标签」选项。
- **外观自动切换**：合并多项目时切换为系统标题栏 + 原生项目 Tab 栏，同时折叠 Winc 顶栏红绿灯留白；拆回单窗口时自动恢复原版无边框透明顶栏。
- **隔离设置窗口与临时窗口**：点击「合并所有窗口」不会误合并设置窗口。
- **重启自动恢复标签组**：按原顺序记录并恢复上次合并的项目标签组（写入 `state.json` 可选字段 `tabGroups`，与官方版双向兼容）。

---

## 如何跟进官方更新并出包

### 方式一：无需本地装 Rust，走 GitHub Actions 云端自动打包（推荐）

云端工作流 [`.github/workflows/fork-macos-release.yml`](.github/workflows/fork-macos-release.yml) 采用与官方一致的 **Ubuntu 交叉编译 + macOS 打包** 两段式方案：
- **Compile（`ubuntu-24.04`，秒启动）**：跑 `cargo fmt`、`cargo test`、`cargo clippy --target aarch64-apple-darwin` 并交叉编译 macOS 二进制，立即产出 `winc-tabs-bin-arm64` Artifact；
- **Package（`macos-26`）**：下载编好的二进制直接打包 `.dmg`；如果碰上 GitHub 公共 macOS 池排队超时，你依然可以直接下载上一步的 `winc-tabs-bin-arm64` 解压后一键替换已安装的官方 Winc：

```bash
./scripts/sync-and-build-macos.sh install-bin ~/Downloads/winc-tabs-bin-arm64
```

官方 `DEEIX-AI/Winc` 发布新稳定版（如 `v0.4.1`）后，在本机仓库目录执行：

```bash
./scripts/sync-and-build-macos.sh sync --sync-only --push --tag
```

脚本会依次完成：
1. 从 `upstream`（`DEEIX-AI/Winc`）拉取最新 `main`；
2. 快进本地 `main`，并将 `feat/macos-project-tabs` rebase 到最新 `main`（如有冲突会安全暂停提示）；
3. 推送 `main`、`feat/macos-project-tabs` 以及新标签 `tabs-v<VERSION>` 到你自己的 GitHub 仓库；
4. 自动触发 `.github/workflows/fork-macos-release.yml`，在云端运行单元测试、编译 macOS `.dmg` 并发布到你的 GitHub Releases。

也可以不打 tag，只推送分支（`./scripts/sync-and-build-macos.sh sync --sync-only --push`），云端会在 Actions Artifacts 中产出 `arm64` `.dmg` 供测试。

### 方式二：本机安装 Rust 后直接编译并替换 `/Applications/winc.app`

```bash
# 仅本地编译
./scripts/sync-and-build-macos.sh build

# 同步官方最新 main + 本地检查 + 编译并备份替换 /Applications/winc.app
./scripts/sync-and-build-macos.sh sync --install
```

---

## 首次打开说明（macOS Gatekeeper）

云端或本地编译的安装包采用 ad-hoc 签名，未经 Apple Developer ID 公证。拖入 `/Applications` 后首次启动如提示「无法验证开发者」或「已损坏」，执行：

```bash
xattr -dr com.apple.quarantine /Applications/winc.app
```

构建时已刻意关闭官方 Sparkle 自动更新通道，避免应用内更新把本分支覆盖为官方原版。
