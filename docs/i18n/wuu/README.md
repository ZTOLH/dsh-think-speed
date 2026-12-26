[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSH 个 Reasoning 搭速度控制

直接嵌勒 DeepSeek Harness 模型选择器里个 ChatGPT 风格思考深度搭速度控制。改自 Microqian2th/dsh-codex-effort-slider（MIT），留牢 reasoning 滑杆搭 DOM 桥，再加真正会改请求个速度档搭 Ultra 小组讨论。

## 主要特點

- Reasoning 滑杆照牢官方菜单个 reasoning.efforts 数量搭 defaultEffort；模型呒 reasoning 就勿注入（fail-open）
- 四档真速度：Standard、Fast（低一档 effort 加工具提醒）、Super Fast（最低 effort，工具限 write/web_search/web_fetch）、Ultra（小组讨论）
- v1.10 起 Ultra 强制小组讨论：Lead 分角色 → 成员并行回答 → 当前模型综合；成员意见收勒可折叠 reasoning 里
- 基准 effort 防止越升越高；手动拖滑杆会把速度重置到 Standard；失败成员补位并记冷却，有官方流兜底

## 快點開始

勒 DSH 插件面板装 `dsh-think-speed`，或跑 `dsh plugin --profile desktop add dsh-think-speed`。
开支持 reasoning 个模型菜单就看得见滑杆搭速度行；Ultra 人数／精度勒侧栏 More → Group Discussion 设。
免费推理通道勒 Windows 要本地 Bun（`~/.bun/bin/bun.exe`），勿要重启 DSH。

## 系統要求

DeepSeek Harness 桌面版搭支持 reasoning efforts 个模型；免费成员通道可选本地 Bun。

## 當心點

- 选速度勿会送 OpenAI service_tier（DSH 适配器呒许个字段）；Super Fast 限工具，读文件或跑 shell 命令要转回来。
- 改自 Microqian2th/dsh-codex-effort-slider（MIT）。

## 授權搭致謝

[MIT](../../../LICENSE)；上头 Microqian2th/dsh-codex-effort-slider 是 MIT。

---

再詳細點、截圖搭技術說明，請看 [完整個中文文檔](../../../README.md)

