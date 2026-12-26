[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSH 嘅 Reasoning 同速度控制

直接嵌喺 DeepSeek Harness 模型揀選器入面嘅 ChatGPT 風格思考深度同速度控制。改自 Microqian2th/dsh-codex-effort-slider（MIT），保留佢嘅 reasoning 滑桿同 DOM 橋，再加真正會改請求嘅速度級別同 Ultra 小組討論。

## 主要特色

- Reasoning 滑桿對應官方選單嘅 reasoning.efforts 數量同 defaultEffort；模型無 reasoning 就唔注入（fail-open）
- 四個真實速度級別：Standard、Fast（低一檔 effort 加工具提醒）、Super Fast（最低 effort，工具限 write/web_search/web_fetch）、Ultra（小組討論）
- v1.10 起 Ultra 強制小組討論：Lead 分配角色 → 成員並行作答 → 當前模型綜合；成員觀點收喺可摺疊 reasoning 入面
- 基準 effort 防止逐步升級；手拖滑桿會將速度重設做 Standard；失敗成員會補位同記錄冷卻，並有官方串流後備

## 快速開始

喺 DSH 外掛面板裝 `dsh-think-speed`，或行 `dsh plugin --profile desktop add dsh-think-speed`。
開支援 reasoning 嘅模型選單就會見到滑桿同速度行；Ultra 人數／精度喺側欄 More → Group Discussion 設。
免費推理通道喺 Windows 需要本機 Bun（`~/.bun/bin/bun.exe`），唔使重啟 DSH。

## 系統要求

DeepSeek Harness 桌面版同支援 reasoning efforts 嘅模型；免費成員通道可選本機 Bun。

## 注意事項

- 選速度唔會送 OpenAI service_tier（DSH 轉接器無呢個欄）；Super Fast 會限工具，讀檔或行 shell 指令要轉返。
- 改自 Microqian2th/dsh-codex-effort-slider（MIT）。

## 授權同致謝

[MIT](../../../LICENSE)；上遊 Microqian2th/dsh-codex-effort-slider 係 MIT。

---

更多詳情、截圖同技術說明，請睇 [完整中文文件](../../../README.md)

