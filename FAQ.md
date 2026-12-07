# 常见问题

## SysMaster-Pro 有安装包吗？

当前没有稳定安装包，只能从源码构建。历史 Release 是旧 Flutter 版本，与当前 Rust 主线不兼容，请勿安装。

## 支持 Windows 7、macOS 或 Linux 吗？

不支持。当前只面向 Windows 10/11 64 位，系统能力依赖 `windows-rs` 原生 API。

## 清理文件会永久删除吗？

不会。临时文件清理使用回收站软删除，可在回收站还原。彻底清除需要手动清空回收站。

## 清理范围包括浏览器缓存吗？

不包括。当前只清理用户 `%TEMP%` 与 `%WINDIR%\Temp`。浏览器缓存、Windows Update 下载目录与用户文档不在清理范围。

## 为什么有些指标显示“未接入”？

表示本次没有采集到有效数据。项目不会把缺测写成 0，也不会用估算值伪装成真实数据。

## “系统优化”会修改服务、网络或虚拟内存吗？

当前不会。系统优化页提供指标快照与清理 / 维护入口；服务、网络适配器、虚拟内存的一键优化仍在规划中。

## 结束进程为什么被拒绝？

结束进程需要二次确认，并核对 PID 当前进程名。受保护进程、名称不一致或缺少预期进程名都会拒绝执行并如实返回结果。

## 这个项目收费吗？

不收费。项目以 GPL-2.0-only 开源，没有付费套餐或闭源高级版。

## 如何报告 Bug 或安全问题？

普通 Bug 走 [Issues](https://github.com/sutchan/SysMaster-Pro/issues)。安全漏洞请勿公开提交，按 [SECURITY](https://github.com/sutchan/SysMaster-Pro/blob/main/.github/SECURITY.md) 私有报告。

## 如何参与贡献？

先读根 [CONTRIBUTING.md](https://github.com/sutchan/SysMaster-Pro/blob/main/CONTRIBUTING.md)，再按 [PR 模板](https://github.com/sutchan/SysMaster-Pro/blob/main/.github/PULL_REQUEST_TEMPLATE.md) 提交。所有 PR 面向 `main`。
