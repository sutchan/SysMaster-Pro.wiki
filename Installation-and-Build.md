# 安装与构建

## 当前发布状态

**当前没有面向最终用户的安装包。** 仓库中的历史 Release 是旧 Flutter 产物，与当前 Rust 主线不兼容，请不要下载安装。

当前主线版本为 `v1.8.225-dev`，只支持从源码构建。稳定安装包会在功能与 CI 门禁满足发布条件后提供。

## 源码构建

前置要求：

- Windows 10/11（64 位）
- Rust stable MSVC 工具链（MSRV 1.99）
- Visual Studio Build Tools（MSVC 链接器 + Windows SDK）
- 不需要 Node.js、npm、WebView2

```powershell
git clone https://github.com/sutchan/SysMaster-Pro.git
cd SysMaster-Pro
cargo run -p sm-ui --locked
```

构建发布二进制：

```powershell
cargo build --release -p sm-ui --locked
# 产物：target\release\sm-ui.exe
```

## 当前交付构建

`src-tauri/` 是 Tauri 2 过渡宿主，CI 仍用它构建当前交付二进制 `sysmaster-tauri.exe`。桌面 UI 主线已经切到 `crates/sm-ui`（Iced），过渡宿主待能力迁移完成后弃用。

```powershell
cd src-tauri
cargo build --release --features custom-protocol --locked
```

## 验证

```powershell
node scripts/check_version_consistency.mjs
node scripts/check_large_files.mjs
node scripts/check_docs_contracts.mjs
node scripts/check_i18n_parity.mjs
node scripts/check_semantic_ids.mjs
```

Rust 编译、Clippy 与测试以 CI 为准。本机缺少 MSVC 工具链时，不应声称已完成编译验证。

## 常见构建失败

| 症状 | 可能原因 | 处理 |
|------|----------|------|
| 找不到 `link.exe` | 未安装 MSVC Build Tools | 安装 Visual Studio Build Tools 的 C++ 生成工具与 Windows SDK |
| `rust-version` 不满足 | 工具链过旧 | 升级到 MSRV 1.99 或更新 |
| 依赖下载失败 | 网络或镜像问题 | 配置 Cargo 镜像后重试 |
| `sm-ui` 启动失败 | 缺少运行库或构建产物不完整 | 重新 `cargo build -p sm-ui --locked`，查看终端错误 |
