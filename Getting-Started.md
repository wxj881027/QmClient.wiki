# 快速开始

这一页帮助你完成下载、安装、首次启动和基础配置。DDNet 的通用玩法、按键、地图和皮肤知识请参考 [DDNet 官方 Getting started](https://wiki.ddnet.org/wiki/Getting_started) 与 [Binds](https://wiki.ddnet.org/wiki/Binds)。

## 下载

优先从 GitHub Releases 获取完整包：

- 最新公开版本：https://github.com/wxj881027/QmClient/releases/latest
- 全部历史版本：https://github.com/wxj881027/QmClient/releases

常见资产选择：

| 平台 | 推荐资产 |
|---|---|
| Windows | `QmClient-windows.zip` 或 `QmClient-windows.7z` |
| macOS | `QmClient-macOS.dmg` |
| Linux | `QmClient-ubuntu.tar.xz` |
| Android | `QmClient-android.apk` |

Windows 用户请下载并解压完整的 QmClient 包。不要只替换 `DDNet.exe`，因为 QmClient 依赖随包提供的数据、图标、资源、语言文件和动态库。

## 首次启动

1. 解压完整包到一个普通目录，例如 `D:/Games/QmClient/`。
2. 启动 `DDNet.exe`。
3. 进入 `Settings`，找到 `QmClient` 或“栖梦”相关页面。
4. 先确认基础体验：分辨率、音频、输入、昵称、服务器浏览器是否正常。
5. 再逐步打开 QmClient 功能，例如 HUD、语音、翻译、碰撞箱或皮肤队列。

## 配置与备份

QmClient 继承 DDNet 的配置体系，并新增 QmClient 专属配置域。QmClient 自有配置使用 `qm_` / `Qm` 前缀，部分历史兼容功能仍可能保留 TClient 或 DDNet 原有前缀。

已知 QmClient 专属配置会保存到 `settings_qimeng.cfg`，Windows 上常见位置在 `%APPDATA%/QmClient/settings_qimeng.cfg`。如果你要迁移机器或重装，建议同时备份整个配置目录，而不是只备份单个文件。

## 更新客户端

推荐更新流程：

1. 备份当前配置目录。
2. 下载新的完整 Release 包。
3. 关闭正在运行的 QmClient。
4. 解压到新目录，或完整覆盖旧目录。
5. 启动后先进入设置页确认资源、语言、皮肤、语音和翻译配置是否仍然正常。

如果更新后出现缺图标、缺语言、启动提示“请使用完整 QmClient 文件夹”等问题，通常是只替换了可执行文件或包没有完整解压。重新下载完整包并覆盖即可。

## 常用绑定示例

可以在控制台中使用 DDNet 的 `bind` 命令绑定 QmClient 功能：

```text
bind h toggle qm_hitbox_mode 0 1
bind mouse5 +showweapontrajectory
bind v +qm_voice_ptt
bind f1 qm_voice_toggle_mic
bind f2 qm_spec_teleport
```

更多绑定语法见 [DDNet Binds](https://wiki.ddnet.org/wiki/Binds)，更多 QmClient 设置见 [设置与命令](Settings-and-Commands)。

## 下一步

- 想知道有哪些功能：看 [功能总览](Features)。
- 想调 HUD、视觉和碰撞箱：看 [HUD 与视觉](HUD-and-Visuals)。
- 想配置语音或翻译：看 [聊天、翻译与语音](Chat-Translate-and-Voice)。
- 出现问题：看 [故障排查](Troubleshooting)。
