# 贡献指南

欢迎为 QmClient 提 issue、补文档、测试 Release 或提交代码。QmClient 基于 DDNet / TaterClient，很多规则来自上游兼容性要求。

## 反馈问题

提交 issue 前建议先确认：

- 是否使用完整 QmClient 包，而不是只替换 `DDNet.exe`。
- 是否能在官方 DDNet 客户端复现。
- 是否使用了最新公开 Release。
- 是否与某个 QmClient 功能开关有关。

Issue 中最好包含：

- QmClient 版本。
- 系统平台。
- 复现步骤。
- 预期行为和实际行为。
- 截图、录屏或控制台报错。
- 相关配置项。

## 文档贡献

适合贡献的文档内容：

- 某个功能的实际使用步骤。
- 常见问题和解决方式。
- 绑定示例。
- 翻译、语音、HUD、皮肤等功能的截图说明。
- 已验证的构建环境说明。

文档应尽量避免写死容易过期的“最新版”信息，下载请链接到 GitHub Releases。

## 代码贡献

开发前建议先阅读：

- `README.md`
- `README_zh.md`
- `AGENTS.md`
- `docs/ai-workflow/ddnet-development.md`
- `docs/ai-workflow/verification.md`

一般原则：

- 保持补丁聚焦，一次只解决一个明确问题。
- 优先遵循 DDNet / QmClient 现有风格。
- QmClient 自有配置使用 `qm_` / `Qm` 前缀。
- 不默认修改协议、物理、预测、碰撞、demo/map/skin 格式。
- 涉及用户可见功能时，补充测试或验证证据。

## 提交前检查

常见检查命令：

```sh
python qmclient_scripts/gate/check_docs.py
python qmclient_scripts/gate/check_gate.py --mode quick
```

Windows 构建：

```bat
qmclient_scripts\cmake-windows.cmd --build cmake-build-release --target game-client -j 14
```

C++ 和 Rust 全量测试：

```bat
qmclient_scripts\cmake-windows.cmd --build cmake-build-release --target run_cxx_tests -j 14
qmclient_scripts\cmake-windows.cmd --build cmake-build-release --target run_rust_tests -j 14
```

## Commit 文案

QmClient 仓库建议使用：

```text
<type>(<scope>): <中文简述>
```

示例：

```text
fix(hud): 修复通知栏位置保存错误
docs(wiki): 补充语音排障说明
feat(translate): 增加出站翻译目标语言配置
```
