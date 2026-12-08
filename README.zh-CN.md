# VCLogg2

VCLogg2（VCLogg）是免费开源的大文件日志查看器（log viewer），支持 Windows、macOS 和 Linux，使用 Rust 与 GPUI 构建。

打开应用日志记录器（logger）生成的日志文件，通过多关键词或正则表达式跨文件搜索、跟随新增内容，并导出匹配行。

[![Latest release](https://img.shields.io/github/v/release/zhaiyanqi/vclogg2?label=version)](https://github.com/zhaiyanqi/vclogg2/releases/latest)
[![Release build](https://github.com/zhaiyanqi/vclogg2/actions/workflows/release-build.yml/badge.svg)](https://github.com/zhaiyanqi/vclogg2/actions/workflows/release-build.yml)
[![CI (manual)](https://img.shields.io/github/actions/workflow/status/zhaiyanqi/vclogg2/ci.yml?branch=main&label=CI%20%28manual%29)](https://github.com/zhaiyanqi/vclogg2/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/github/license/zhaiyanqi/vclogg2)](LICENSE)

[项目主页](https://zhaiyanqi.github.io/vclogg2/) · [下载](https://github.com/zhaiyanqi/vclogg2/releases/latest) · [Wiki 文档](wiki/zh-CN/Home.md) · [English](README.md)

![VCLogg2：海量日志，信号清晰](doc/assets/readme-hero-zh-CN.jpg)

## 特性

- **大文件浏览** — 后台索引、按需解码和虚拟化滚动。
- **灵活检索** — 多关键词、正则与页内查找，支持当前文件、已打开标签和目录范围。
- **实时日志** — 自动刷新持续增长的日志，支持末尾跟随。
- **日志分析** — 行标记、颜色标签、结果分组与流式导出。
- **原生工作区** — 多标签、多窗口、自动编码检测与会话恢复。

## 运行截图

### 大文件检索与颜色高亮

![100 MiB 日志文件搜索与颜色高亮](screenshot/屏幕截图%202026-12-02%20000530.png)

### 设置与实时预览

![设置窗口中的日志阅读配置与实时预览](screenshot/屏幕截图%202026-12-02%20000547.png)

### 多标签工作区

![多标签日志查看区与路径导航栏](screenshot/屏幕截图%202026-12-02%20000511.png)

## 下载

从[最新版本](https://github.com/zhaiyanqi/vclogg2/releases/latest)下载对应平台的安装包：

| 平台 | 格式 | 安装方式 |
| --- | --- | --- |
| Windows 10/11 · x64 | 便携 ZIP / 安装 EXE | 解压后运行 `vclogg2.exe`，或运行安装向导 |
| macOS 15 · Apple Silicon | DMG | 将 `VCLogg2.app` 拖入 Applications |
| Linux · x86_64（Ubuntu 22.04） | tar.gz | 解压后运行 `./Install-VCLogg2-linux.sh --launch` |

数据目录见[安装与升级](wiki/zh-CN/Installation.md)，签名说明见[构建与发布](wiki/zh-CN/Build-and-Release.md)。当前 macOS 包使用临时签名，尚未公证。

[代码签名政策](wiki/zh-CN/Code-Signing-Policy.md) · [隐私说明](wiki/zh-CN/Privacy-Notice.md)

## 从源码构建

[源码构建指南](wiki/zh-CN/Building.md)提供 Rust 与平台依赖、完整环境配置、Debug/Release 命令和验证说明。构建与打包脚本统一保留在 `scripts/`，使用仓库中的 `Cargo.lock`。

可选的云端过滤器服务端位于 [`server/`](server/README.md)。标签发布会附带 Windows/Linux 服务端包；本地通过 `scripts/package-server-release.sh` 或 `scripts/package-server-release.ps1` 打包。

## 文档与贡献

详细文档以中英双语统一维护在主仓库 [wiki/](wiki/README.md)，并通过 mdBook 与官网一起发布。

- [快速上手](wiki/zh-CN/Getting-Started.md) · [界面导览](wiki/zh-CN/Interface.md) · [键盘快捷键](wiki/zh-CN/Keyboard-Shortcuts.md)
- [搜索与过滤](wiki/zh-CN/Search-and-Filters.md) · [动态日志](wiki/zh-CN/Live-Logs.md) · [设置](wiki/zh-CN/Settings.md)
- [项目概况](wiki/zh-CN/Project-Overview.md) · [技术栈](wiki/zh-CN/Technology-Stack.md) · [架构](wiki/zh-CN/Architecture.md)
- [贡献指南](wiki/zh-CN/Contributing.md) · [常见问题](wiki/zh-CN/Troubleshooting.md) · [全部文档](wiki/zh-CN/Home.md)

欢迎提交 Issue 和 Pull Request。

提交信息使用英文 Conventional Commit 标题，正文通过 `English:` / `中文:` 提供对应的双语说明。运行 `git config --local commit.template .gitmessage` 启用[提交模板](.gitmessage)。发布记录分为英文和简体中文两个区域，并按变更类型分组。

## 致谢

参见[英文 README](README.md#acknowledgments)。

## 许可证

[Apache License 2.0](LICENSE)。
