# 故障排查

这一页收集 QmClient 常见问题。DDNet 通用问题也可以参考 [DDNet 官方 Troubleshooting](https://wiki.ddnet.org/wiki/Troubleshooting)。

## 安装后缺资源或提示只安装了 DDNet.exe

现象：

- 启动后缺图标、缺语言、缺背景或资源。
- 客户端提示“你可能只安装了 DDNet.exe”或要求使用完整 QmClient 文件夹。

处理：

1. 从 https://github.com/wxj881027/QmClient/releases/latest 下载完整包。
2. 完整解压，不要只替换 `DDNet.exe`。
3. 保留包内的 `data/`、`ddnet-libs/`、语言文件、图标和动态库。
4. 重新启动客户端。

## 设置页卡顿或资源加载慢

处理建议：

- 等待皮肤、资源和预览后台加载完成。
- 减少高分辨率自定义皮肤和资源数量。
- 降低 `cl_skins_loaded_max`。
- 检查 `qm_assets_preview_budget_percent` 和 `qm_assets_preview_budget_mb_override`。
- 开发诊断时可打开 `qm_perf_debug` 和 `qm_perf_logfile`。

## 语音没有声音

按顺序检查：

1. `qm_voice_enable` 是否开启。
2. 系统是否允许 QmClient 使用麦克风。
3. `qm_voice_list_devices` 是否能列出输入/输出设备。
4. 输入设备和输出设备是否选对。
5. 麦克风是否被 `qm_voice_mic_mute` 静音。
6. PTT 是否绑定并按下，例如 `bind v +qm_voice_ptt`。
7. 是否进入服务器，语音链路通常需要在线上下文。

如果只想测试本机采集，先使用语音测试模式，不要一开始就排查服务器。

## 翻译不可用

按后端检查：

| 后端 | 常见问题 |
|---|---|
| `llm` | API Key 未填、模型名错误、endpoint 不兼容 OpenAI API |
| `tencentcloud` | SecretId / SecretKey / Region 错误 |
| `libretranslate` | endpoint 不可访问或 API Key 缺失 |
| `ftapi` | 后端服务不稳定或自动翻译开关未启用 |

常用配置：

- `qm_translate_backend`
- `qm_translate_target`
- `qm_translate_auto`
- `qm_translate_auto_outgoing`
- `qm_translate_outgoing_target`
- `qm_translate_llm_provider`

先用手动命令 `translate` 或 `translate_id` 验证，再打开自动翻译。

## 服务器提示、聊天或 HUD 消失

可能原因：

- 通知栏接管了服务器系统消息。
- 禅模式隐藏了聊天、系统提示、HUD 或地图进度。
- 主播模式隐藏了名字或皮肤。

优先检查：

- `qm_hud_notifications_system`
- `qm_hud_notifications_use_category_filters`
- `qm_focus_mode`
- `qm_focus_mode_hide_chat`
- `qm_focus_mode_hide_system_messages`
- `qm_focus_mode_hide_hud`
- `qm_streamer_hide_names`
- `qm_streamer_hide_skins`

## 碰撞箱或辅助线太乱

处理建议：

- 降低 `qm_hitbox_alpha`。
- 只保留必要图层，例如关闭 `qm_hitbox_show_weapons`。
- 把 `qm_hitbox_player_scope` 调成 0 或 1。
- 降低 `qm_weapon_trajectory_alpha`。
- 录制教学时再开启，不建议长期全开所有图层。

## 皮肤或资源加载异常

处理建议：

- 确认完整包安装。
- 删除或移走最近新增的自定义皮肤。
- 降低 `cl_skins_loaded_max`。
- 关闭全图皮肤队列轮换：`qm_skin_queue_rotate_map 0`。
- 如果 WebP 资源异常，换回 PNG 测试。

## 更新后配置异常

建议：

1. 备份配置目录。
2. 临时重命名 `settings_qimeng.cfg`，让客户端生成默认 QmClient 配置。
3. 如果问题消失，再把旧配置中需要的配置项逐步迁回。
4. 如果问题仍存在，用干净完整包复现。

## 报告问题时带什么信息

提交 issue 时尽量包含：

- QmClient 版本和下载来源。
- 操作系统。
- 是否完整包安装。
- 是否能在官方 DDNet 客户端复现。
- 复现步骤。
- 本地控制台关键报错。
- 相关配置或截图。

Issue 入口：https://github.com/wxj881027/QmClient/issues
