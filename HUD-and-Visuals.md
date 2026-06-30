# HUD 与视觉

这一页整理 QmClient 中和 HUD、画面表现、练习可视化有关的功能。通用 DDNet 方块、武器和技巧机制仍以 [DDNet 官方 wiki](https://wiki.ddnet.org/wiki/Main_Page) 为准。

## HUD 编辑器

HUD 编辑器用于调整 HUD 模块位置和大小。常见能力包括：

- 按住鼠标左键拖动 HUD 模块。
- 拖动时吸附屏幕边缘、中线和其他 HUD 模块。
- 鼠标悬停模块并滚动滚轮可缩放。
- 按 `Esc` 退出 HUD 编辑器。
- 支持一键恢复默认布局。

布局会保存到 `qm_hud_editor_layout`。

## 通知栏

通知栏可以接管部分服务器系统提示和 echo 消息，把它们从聊天流中整理成右侧或贴边通知。

主要配置：

- `qm_hud_notifications_system`：接管服务器系统提示。
- `qm_hud_notifications_echo`：接管 echo 消息。
- `qm_hud_notifications_use_category_filters`：使用分类过滤。
- `qm_hud_notifications_show_prompts`：显示重要服务器提示。
- `qm_hud_notifications_max_visible`：最大显示数量。
- `qm_hud_notifications_hold_ms`：停留时间。

如果你发现服务器提示“消失了”，先检查通知栏是否开启了分类过滤或禅模式是否隐藏系统提示。

## 碰撞箱模式

碰撞箱模式用于本地可视化地图危险边界、Tee 碰撞范围、拾取物范围和武器交互范围，适合练习、测图和教学录制。

常用配置：

| 配置 | 说明 |
|---|---|
| `qm_hitbox_mode` | 碰撞箱模式总开关 |
| `qm_hitbox_show_map` | 显示 Freeze / Death 等地图危险边界 |
| `qm_hitbox_show_tees` | 显示 Tee 碰撞体 |
| `qm_hitbox_show_pickups` | 显示拾取物范围 |
| `qm_hitbox_show_weapons` | 显示武器交互范围 |
| `qm_hitbox_player_scope` | 玩家范围，0=本地，1=本地+分身，2=所有玩家 |
| `qm_hitbox_alpha` | 全局透明度 |

推荐绑定：

```text
bind h toggle qm_hitbox_mode 0 1
```

说明：碰撞箱模式显示的是客户端基于已有信息和预测做出的可视化，不改变服务端判定。

## 武器弹道与输入叠加

武器弹道辅助线用于显示武器轨迹或预测路径。常用配置：

- `qm_weapon_trajectory`
- `qm_weapon_trajectory_color`
- `qm_weapon_trajectory_width`
- `qm_weapon_trajectory_alpha`

推荐绑定：

```text
bind mouse5 +showweapontrajectory
```

输入叠加用于把移动、跳跃、钩子、开火等输入显示在画面上，适合录制和教学：

- `qm_input_overlay`
- `qm_input_overlay_scale`
- `qm_input_overlay_opacity`
- `qm_input_overlay_pos_x`
- `qm_input_overlay_pos_y`

## 名字牌与坐标提示

名字牌增强包含坐标显示、自己坐标、他人坐标和 X 对齐提示。

常用配置：

- `qm_nameplate_coord_x`
- `qm_nameplate_coord_y`
- `qm_nameplate_coords_own`
- `qm_nameplate_coords`
- `qm_nameplate_coord_x_align_hint`
- `qm_nameplate_coord_x_align_hint_strict`
- `qm_nameplate_coord_x_align_hint_window_ms`

X 对齐提示适合练习需要横坐标对齐的点位。严格模式会减少误判，但也更容易错过短暂对齐。

## 灵动岛、媒体与歌词

QmClient 提供顶部灵动岛、系统媒体控制和歌词 HUD。歌词支持在线来源和本地文件，并可按行数、字号、透明度、颜色、逐字高亮等调整。

常用配置：

- `qm_smtc_enable`
- `qm_smtc_show_hud`
- `qm_lyrics`
- `qm_lyrics_source`
- `qm_lyrics_auto_fetch`
- `qm_lyrics_cache_enable`
- `qm_lyrics_font_size`
- `qm_lyrics_opacity`
- `qm_lyrics_offset_ms`

如果歌词搜索失败，先确认媒体信息是否能被系统媒体控制读取，再检查网络、代理和歌词来源配置。

## 皮肤与资源

QmClient 支持皮肤队列、皮肤切换动画、全图皮肤轮换和资源预览预算。

常用配置：

- `qm_skin_queue_interval`
- `qm_skin_queue_length`
- `qm_skin_queue_rotate_map`
- `qm_skin_change_transition`
- `qm_skin_change_transition_type`
- `qm_skin_change_transition_ms`
- `qm_assets_preview_budget_mb_override`
- `qm_assets_preview_budget_percent`

高分辨率皮肤或大量自定义资源可能导致显存压力。出现资源加载缓慢或显存不足提示时，先降低资源预览预算、减少自定义资源数量，或降低 `cl_skins_loaded_max`。

## 禅模式

禅模式用于减少画面噪音。它可以隐藏名字、名字牌、HUD、聊天、系统提示、地图进度、计分板、方向提示、辅助线，也可以静音部分音效。

相关配置以 `qm_focus_mode` 和 `qm_focus_mode_*` 为主。建议先只打开需要的隐藏项，避免误以为聊天或服务器提示丢失。
