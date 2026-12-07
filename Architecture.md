# 架构说明

SysMaster-Pro 使用纯 Rust 工作区，依赖方向严格单向：

```text
sm-ui (Iced 0.14, 10 屏)
  → sm-app (13 个采集 / 写操作门面)
    → sm-sys (windows-rs 原生能力)
      → sm-core (模型 / 契约 / 配置 / 维护编排)
```

- `sm-elevate` 是独立叶子 crate，提供提权 token 与白名单操作骨架。
- `src-tauri/` 是 Tauri 2 过渡宿主（独立 workspace），CI 仍构建交付二进制，待能力迁移完成后弃用。
- `site/` 是纯 HTML 项目介绍页，不是应用界面。
- `docs/` 是文档体系，任务 SSOT 为 `docs/tasks.md`。

## 关键契约

- `PlatformCall<T>` 三态：成功 / 降级 / 失败，IPC 边界不得退化为默认值。
- `CollectList<T>` 区分“采集失败”和“真实空列表”。
- `SystemMetric` 数值字段为 `Option`，`None` 表示未测得。
- 写操作使用参数数组调用原生 API，不经 shell 拼接。
- 清理只走白名单目录与回收站软删，路径缺失时 fail-closed。

## 代码入口

| 层 | 路径 |
|----|------|
| 桌面 UI | `crates/sm-ui/src/` |
| 用例门面 | `crates/sm-app/src/collection.rs` |
| 原生能力 | `crates/sm-sys/src/` |
| 模型契约 | `crates/sm-core/src/models/` |
| 过渡宿主 | `src-tauri/src/` |

架构硬约束与模块细则见 [架构规范](https://github.com/sutchan/SysMaster-Pro/blob/main/docs/standards/architecture-spec.md)。
