[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSH 思考程度與速度外掛

ChatGPT 式的「思考程度 + 速度」控制元件，直接長在 DSH 的模型選擇器裡。基於 Microqian2th/dsh-codex-effort-slider（MIT）改編，保留推理檔位滑條與 DOM 橋，新增一排真正影響請求的速度檔與 Ultra 小組討論。

## 核心功能

- 推理滑條完全照抄官方模型選單的 reasoning.efforts 檔位數與 defaultEffort，無推理能力則不注入（fail-open）
- 速度四檔真實生效：標準、快速（降一檔+工具提醒）、超級快速（最低檔+工具表僅留 write/web_search/web_fetch）、Ultra（小組討論）
- Ultra 自 v1.10 起強制小組討論：Lead 先分工 → 成員並行作答 → 當前模型綜合，成員觀點收在可展開的思考過程裡
- 基準檔防棘輪、手動拖滑條自動回到標準；失敗成員補位與冷卻臺賬，任意環節失敗退回官方流

## 快速開始

在 DSH 外掛面板安裝 `dsh-think-speed`，或透過 `dsh plugin --profile desktop add dsh-think-speed`。
開啟支援推理等級的模型選單即可看到滑條與下方速度檔；Ultra 的人數與精度在側邊欄「更多 → 小組討論」設定。
SUPER FAST 車道需本機 Bun（Windows 安裝到 `~/.bun/bin/bun.exe`，無需重啟 DSH）。

## 系統需求

DeepSeek Harness 桌面端及支援推理等級的模型；免費成員線路可選安裝 Bun。

## 注意事項

- 選檔不會傳送 OpenAI 的 service_tier（DSH 適配層無該欄位）；超級快速檔會裁剪工具表，需讀檔案/跑命令時請切回標準或快速。
- 改編自 Microqian2th/dsh-codex-effort-slider（MIT）。

## 授權與致謝

[MIT](../../../LICENSE)；上游 Microqian2th/dsh-codex-effort-slider 為 MIT。

---

更多細節、螢幕截圖與完整說明請見 [完整簡體中文文件](../../../README.md)

