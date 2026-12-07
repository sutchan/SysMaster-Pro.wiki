# SysMaster-Pro Wiki

SysMaster-Pro 是一款使用 **Rust + Iced 0.14** 构建的开源 Windows 10/11 系统监控、清理与优化工具。当前处于开发主线（`v1.8.225-dev`），**尚未发布稳定安装包**；历史 Flutter Release 与当前 Rust 主线不兼容。

## 从这里开始

- [安装与构建](Installation-and-Build) — 当前发布状态、源码构建、验证方式
- [功能说明](Features) — 10 个界面、能力边界与安全设计
- [常见问题](FAQ) — 安装、清理、指标“未接入”、贡献与安全报告
- [架构说明](Architecture) — `sm-ui → sm-app → sm-sys → sm-core` 单向依赖
- [参与贡献](Contributing) — 规范入口、提交与 PR 流程

## 项目速览

| 项目 | 信息 |
|------|------|
| 定位 | Windows 10/11 系统监控、清理与优化 |
| 平台 | Windows 10/11，x64 |
| 技术栈 | Rust、Iced 0.14、`windows-rs` |
| 界面 | 10 屏，简单版 / 专家版，简繁英三语 |
| 许可证 | GPL-2.0-only |
| 源码 | <https://github.com/sutchan/SysMaster-Pro> |
| 文档 | <https://github.com/sutchan/SysMaster-Pro/tree/main/docs> |

## 核心原则

- 未采集到的指标显示“未接入”，不用 0 或估算值填充。
- 临时文件清理使用回收站软删除，可在回收站还原。
- 结束进程、启动项开关等写操作有确认与身份复核。
- 规划中的能力不会写成已可用功能。

## 当前能力

- 实时查看 CPU、内存、磁盘、网络
- 清理系统与用户 `Temp` 临时文件
- 管理注册表 Run/RunOnce、启动文件夹、系统服务、计划任务
- 整理可回收的工作集内存
- 进程枚举与结束、网络连接与测速、日志查看、定时维护

> 本 Wiki 是仓库文档的摘要入口。完整安装、功能、API 与排障说明以 [`docs/`](https://github.com/sutchan/SysMaster-Pro/tree/main/docs) 为准。
