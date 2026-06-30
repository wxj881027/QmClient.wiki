# 聊天、翻译与语音

QmClient 对聊天交互做了较多增强，也内置了翻译和语音聊天。这里按日常使用顺序整理。

## 聊天功能

常见功能：

- 聊天气泡：在玩家头顶显示聊天内容。
- 聊天记录：自动保存聊天日志并按天数保留。
- 屏蔽词：按词表替换聊天文本。
- 关键词回复：按规则自动回复，可选正则和 dummy。
- 聊天草稿：关闭聊天后保留未发送内容。
- 通知栏：把服务器系统提示和 echo 消息从聊天流中拆出来。

常用配置：

| 配置 | 说明 |
|---|---|
| `qm_chat_bubble` | 显示聊天气泡 |
| `qm_chat_bubble_duration` | 气泡显示秒数 |
| `qm_chat_log_auto_save` | 自动保存聊天记录 |
| `qm_chat_log_keep_days` | 聊天记录保留天数 |
| `qm_block_words_enabled` | 启用屏蔽词 |
| `qm_block_words_list` | 屏蔽词列表，逗号分隔 |
| `qm_keyword_reply_enabled` | 启用关键词回复 |
| `qm_keyword_reply_rules` | 关键词回复规则 |
| `qm_chat_save_draft` | 保留聊天草稿 |

关键词回复规则格式见配置说明：每行可写成 `关键词=>回复`，也可加 `[rename]`、`[regex]` 等标记。

## 翻译

翻译功能分为入站翻译和出站翻译：

- 入站翻译：把收到的聊天消息翻译成目标语言。
- 出站翻译：把自己即将发送的消息翻译成目标语言后发送。

支持后端：

- `llm`
- `tencentcloud`
- `libretranslate`
- `ftapi`

常用配置：

| 配置 | 说明 |
|---|---|
| `qm_translate_backend` | 翻译后端 |
| `qm_translate_target` | 入站翻译目标语言 |
| `qm_translate_auto` | 自动翻译入站消息 |
| `qm_translate_auto_outgoing` | 自动翻译出站消息 |
| `qm_translate_outgoing_target` | 出站翻译目标语言 |
| `qm_translate_source` | 源语言，`auto` 表示自动检测 |
| `qm_translate_llm_provider` | LLM Provider |
| `qm_translate_llm_concurrency` | LLM 翻译并发数 |

常用命令：

```text
translate
translate <name>
translate_id <id>
```

如果翻译按钮提示 API Key 未设置，请进入翻译设置页填对应后端的 key 或 endpoint。LLM 后端支持 ZhipuAI、DeepSeek、OpenAI 和自定义 OpenAI-compatible endpoint。

## 语音聊天

语音聊天支持 PTT、输入/输出设备选择、RNNoise 降噪、VAD、距离衰减、名单过滤、本地测试和服务器回环测试。

首次配置建议：

1. 打开 `qm_voice_enable`。
2. 进入语音设置，选择输入和输出设备。
3. 绑定 PTT：

```text
bind v +qm_voice_ptt
```

4. 用本地测试模式确认麦克风能采集。
5. 进入服务器后观察语音连接状态。

常用命令：

```text
qm_voice_list_devices
qm_voice_set_input_device "<device name>"
qm_voice_set_output_device "<device name>"
qm_voice_clear_input_device
qm_voice_clear_output_device
qm_voice_toggle_mic
qm_voice_set_mic 1
qm_voice_set_mic 0
```

常用配置：

| 配置 | 说明 |
|---|---|
| `qm_voice_enable` | 启用语音 |
| `qm_voice_server` | 语音服务器地址 |
| `qm_voice_input_device` | 输入设备 |
| `qm_voice_output_device` | 输出设备 |
| `qm_voice_volume` | 播放音量 |
| `qm_voice_mic_volume` | 麦克风音量 |
| `qm_voice_mic_mute` | 麦克风静音 |
| `qm_voice_noise_suppress_enable` | 噪声抑制模式 |
| `qm_voice_vad_enable` | 启用 VAD |
| `qm_voice_test_mode` | 语音测试模式 |
| `qm_voice_show_connection_status` | 显示连接状态 |

## 语音排障

| 现象 | 处理 |
|---|---|
| 没有输入设备 | 检查系统麦克风权限，重新插拔设备，运行 `qm_voice_list_devices` |
| 麦克风打开失败 | 选择另一个输入设备，或清空配置回到系统默认 |
| 听不到别人 | 确认双方在同服、语音已开启、语音服务器地址一致 |
| 别人听不到你 | 确认 PTT 是否按下、麦克风未静音、VAD 阈值不过高 |
| 声音断续 | 降低噪声抑制强度，检查网络抖动，尝试降低码率 |
| 旁观时听不到目标 | 检查 `qm_voice_hear_on_spec_pos` 和旁观收听相关设置 |

更多通用故障见 [故障排查](Troubleshooting)。
