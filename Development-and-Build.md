# 构建与开发

这一页面向想从源码构建、调试或贡献 QmClient 的开发者。QmClient 主语言是 C++，同时包含 Rust、Python 和少量平台相关脚本。

## 仓库

- 主仓库：https://github.com/wxj881027/QmClient
- 上游基础：DDNet / TaterClient
- 构建系统：CMake
- 依赖管理：Git submodules，主要在 `ddnet-libs/`

克隆后请初始化子模块：

```sh
git submodule update --init --recursive
```

## Windows 构建

Windows 推荐使用仓库包装脚本，让 CMake 在可用的 MSVC 环境中运行：

```bat
qmclient_scripts\cmake-windows.cmd -S . -B cmake-build-release
qmclient_scripts\cmake-windows.cmd --build cmake-build-release --target game-client -j 14
```

常规构建目录是 `cmake-build-release`，生成目标通常是 `DDNet.exe`。如果当前 shell 没有注入 VS/MSVC 环境，不要直接使用裸 `cmake`。

## Linux / macOS 构建

```sh
cmake -S . -B cmake-build-release
cmake --build cmake-build-release --target game-client -j 14
```

在 Windows 宿主上验证 Linux 构建时，建议走 WSL 并使用独立目录，例如 `cmake-build-linux-release`，不要复用 Windows 的 build 目录。

## 测试

Windows:

```bat
qmclient_scripts\cmake-windows.cmd --build cmake-build-release --target run_cxx_tests
qmclient_scripts\cmake-windows.cmd --build cmake-build-release --target run_rust_tests
```

Linux / macOS:

```sh
cmake --build cmake-build-release --target run_cxx_tests
cmake --build cmake-build-release --target run_rust_tests
```

同一个 build 目录里的 `game-client`、`testrunner`、`run_cxx_tests`、`run_rust_tests`、`package_default` 不要并行执行。

## Gate

QmClient 自有 gate 入口在 `qmclient_scripts/gate/`：

```sh
python qmclient_scripts/gate/check_docs.py
python qmclient_scripts/gate/check_gate.py --mode quick
python qmclient_scripts/gate/check_gate.py --mode default
python qmclient_scripts/gate/check_gate.py --mode full
```

一般规则：

- 纯文档或治理脚本改动：至少跑 `check_docs.py`。
- 常规代码改动：至少跑 `check_gate.py --mode quick`。
- 提交前如环境允许，优先补到 `--mode default`。
- `full` 更重，适合集中收口或准发布。

## 修改范围建议

QmClient 自有功能通常集中在：

- `src/game/client/components/qmclient/`
- `src/game/client/QmUi/`
- `src/engine/shared/config_variables_qmclient.h`
- `qmclient_scripts/`
- `docs/`
- `data/languages/` 与 `qmclient_scripts/languages_qmclient/`

除非任务明确要求，尽量不要改协议字段、物理、预测、碰撞、demo/map/skin 格式、上游核心引擎或服务器玩法。

## i18n

新增或删除本地化文案后，按顺序运行：

```sh
python qmclient_scripts/languages_qmclient/extract_strings.py
python qmclient_scripts/languages_qmclient/generate_all.py
python qmclient_scripts/languages_qmclient/validate.py
python qmclient_scripts/languages_qmclient/review_duplicate_entries.py --show-groups 0 --show-unused 0
```

`qmclient_scripts/languages_qmclient/translations/i18n/*.toml` 是翻译维护源，`data/languages/*.txt` 是运行时生成产物。

## 性能诊断

QmClient 提供性能日志和设置页性能分析脚本。常用配置包括：

- `qm_perf_debug`
- `qm_perf_logfile`
- `qm_perf_debug_threshold_ms`
- `qm_ui_runtime_v2_debug`

开发性能相关功能时，不要只凭体感判断，要保留可复现的日志、脚本命令和结果。
