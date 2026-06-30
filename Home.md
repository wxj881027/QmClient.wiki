

# QmClient Wiki

QmClient（栖梦客户端）是基于 DDNet / TaterClient 的第三方定制客户端，目标是在保持 DDNet 核心玩法兼容的前提下，提供更现代的 UI、HUD、聊天、翻译、语音、视觉辅助和直播导播能力。

本 wiki 的结构参考 [DDNet 官方 wiki](https://wiki.ddnet.org/wiki/Main_Page)：官方 wiki 负责 DDNet 通用玩法、机制、地图、绑定和皮肤等基础知识；这里重点记录 QmClient 自己增加或改写的使用入口、功能说明、构建方式和排障路径。

## 快速入口

| 入口 | 用途 |
|---|---|
| [快速开始](Getting-Started) | 下载、安装、首次配置、更新和备份 |
| [功能总览](Features) | 按 UI、HUD、聊天、语音、视觉辅助等分类了解 QmClient |
| [HUD 与视觉](HUD-and-Visuals) | HUD 编辑器、通知栏、碰撞箱、弹道、歌词和皮肤相关功能 |
| [聊天、翻译与语音](Chat-Translate-and-Voice) | 聊天交互、自动翻译、语音聊天和常见问题 |
| [设置与命令](Settings-and-Commands) | QmClient 主要配置变量、绑定示例和命令参考 |
| [构建与开发](Development-and-Build) | 从源码构建、测试、gate 和开发约定 |
| [故障排查](Troubleshooting) | 常见安装、启动、语音、翻译、性能和资源问题 |
| [贡献指南](Contributing) | 提 issue、写文档、开发和提交前检查 |

## 外部资源

| 资源 | 链接 |
|---|---|
| QmClient 仓库 | https://github.com/wxj881027/QmClient |
| 最新公开 Release | https://github.com/wxj881027/QmClient/releases/latest |
| QmClient 网站 | https://qmclient.icu |
| DDNet 官网 | https://ddnet.org |
| DDNet 官方 wiki | https://wiki.ddnet.org/wiki/Main_Page |
| DDNet 设置与命令 | https://wiki.ddnet.org/wiki/Settings_and_Commands |
| DDNet 绑定教程 | https://wiki.ddnet.org/wiki/Binds |

## QmClient 与 DDNet

QmClient 默认不改变 DDNet 的服务器协议、物理、地图、demo、皮肤格式或 rank 语义。大多数能力都是本地客户端功能，例如 HUD、菜单、聊天显示、语音、翻译、视觉提示和开发诊断。

如果你想学习 DDNet 的通用玩法，请优先看官方页面：

- [Getting started](https://wiki.ddnet.org/wiki/Getting_started)
- [Common Terminology](https://wiki.ddnet.org/wiki/Common_Terminology)
- [Binds](https://wiki.ddnet.org/wiki/Binds)
- [Touch controls](https://wiki.ddnet.org/wiki/Touch_controls)
- [Mapping](https://wiki.ddnet.org/wiki/Mapping)
- [Skin Creation](https://wiki.ddnet.org/wiki/Skin_Creation)
- [Troubleshooting](https://wiki.ddnet.org/wiki/Troubleshooting)

## 维护说明

本 wiki 首版整理于 2026-06-30，内容基于 QmClient 仓库 README、更新日志、配置变量、脚本说明以及 DDNet 官方 wiki 主入口结构编写。功能仍会随客户端继续演进，遇到页面描述与实际客户端不一致时，以当前 Release 和源码为准。
