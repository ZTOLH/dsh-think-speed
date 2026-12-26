[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Reasoning at Speed Controls para sa DSH

ChatGPT-style na kontrol sa lalim ng pag-iisip at bilis, direktang naka-embed sa model picker ng DeepSeek Harness. Inangkop mula sa Microqian2th/dsh-codex-effort-slider (MIT), pinanatili ang reasoning slider at DOM bridge, idinagdag ang mga antas ng bilis na tunay na nagbabago ng requests at ang Ultra group discussion.

## Mga Pangunahing Tampok

- Ang reasoning slider ay sumasalamin sa bilang ng reasoning.efforts at defaultEffort ng opisyal na menu; walang injection kung walang reasoning ang modelo (fail-open)
- Apat na tunay na antas ng bilis: Standard, Fast (isang antas na mas mababa + tool reminders), Super Fast (pinakamababang antas + tool na limitado sa write/web_search/web_fetch), Ultra (group discussion)
- Mula v1.10 pinapairal ng Ultra ang group discussion: Lead ang nagbabahagi ng roles → sabay-sabay na sumasagot ang mga miyembro → pinagsasynthesis ng kasalukuyang modelo; nananatili sa collapsible reasoning ang mga view ng miyembro
- Pinipigilan ng baseline effort ang pag-iral ng ratcheting; ang manu-manong paghila ay nagrereset ng bilis sa Standard; pinapalitan ang nabigong miyembro may cooldown tracking at fallback sa opisyal na stream

## Mabilis na Pagsisimula

I-install ang `dsh-think-speed` mula sa DSH plugin panel o `dsh plugin --profile desktop add dsh-think-speed`.
Buksan ang menu ng model na may reasoning support para makita ang slider at speed row; i-configure ang Ultra size/precision sa sidebar More → Group Discussion.
Ang libreng inference lane ay nangangailangan ng lokal na Bun sa Windows (`~/.bun/bin/bun.exe`), nang hindi ini-restart ang DSH.

## Mga Kinakailangan sa System

DeepSeek Harness Desktop at model na sumusuporta sa reasoning efforts; opsyonal ang lokal na Bun para sa libreng member lane.

## Mga Tala

- Ang pagpili ng bilis ay hindi nagpapadala ng OpenAI service_tier (walang ganoong field ang DSH adapter); pinipigilan ng Super Fast ang mga tool, kaya bumalik para sa pagbabasa ng file o shell commands.
- Inangkop mula sa Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensya at Kredito

[MIT](../../../LICENSE); ang upstream Microqian2th/dsh-codex-effort-slider ay MIT.

---

Para sa buong detalye, screenshot at teknikal na tala, tingnan ang [Buong dokumentasyong Tsino](../../../README.md)

