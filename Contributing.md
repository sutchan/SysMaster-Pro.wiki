# 参与贡献

开发规范的唯一权威源是仓库根 [CONTRIBUTING.md](https://github.com/sutchan/SysMaster-Pro/blob/main/CONTRIBUTING.md)。本页只做入口指引，不重复规范正文。

## 开始之前

1. 阅读根 `CONTRIBUTING.md` 的术语基线、目录结构、提交格式、审查流程与安全红线。
2. 确认改动范围属于当前主线；规划功能不得写成已实现。
3. 所有 PR 面向 `main`，不要新建 `dev` / `develop` 分支。

## 本地检查

```powershell
node scripts/check_version_consistency.mjs
node scripts/check_large_files.mjs
node scripts/check_docs_contracts.mjs
node scripts/check_i18n_parity.mjs
node scripts/check_semantic_ids.mjs
```

Rust 侧以 CI 为准：

```powershell
cargo fmt --all --check
cargo clippy --workspace --all-targets --exclude sm-ui -- -D warnings
cargo test --workspace --locked --exclude sm-ui
```

## 提交与 PR

- 提交信息遵循 `<type>: <description>`，type 共 10 种。
- PR 标题同样遵循该格式，description ≤50 字符、首字母小写、动词开头、无句号。
- PR 描述写清变更内容、动机、关联 Issue 与验证方式。
- 受限环境（无 MSVC 链接器）请如实标注“待 CI 验证”，不得声称已编译通过。

## 行为与安全

- 参与讨论与提交请遵守 [行为准则](https://github.com/sutchan/SysMaster-Pro/blob/main/.github/CODE_OF_CONDUCT.md)。
- 安全漏洞请勿公开提交，按 [SECURITY](https://github.com/sutchan/SysMaster-Pro/blob/main/.github/SECURITY.md) 私有报告。
