[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSH ཡི་རྒྱུ་མཚན་དང་མགྱོགས་ཚད་ཚོད་འཛིན།

ChatGPT-style thinking depth and speed controls embedded directly in the DeepSeek Harness model picker. Microqian2th/dsh-codex-effort-slider (MIT) ལས་བསྒྱུར་ཏེ་དེའི་གོ་དོན་དང་ DOM སྦྲེལ་སྒོར་འཇོག་པ་དང་། མགྱོགས་ཚད་ཀྱི་རིམ་པ་ཁ་སྣོན་བྱས་ཡོད།

## ཁྱད་ཆོས་

- Reasoning slider ནི་གཞུང་འབྲེལ་གྱི་གདམ་ཁ་གི་ reasoning.efforts count དང་ defaultEffort ཟེར་བ་དེ་འདྲ་རེད། གལ་ཏེ་དཔེ་གཞི་ནང་ reasoning མེད་ན་ injection བྱེད་མི་ཆོག (fail-open)
- དངོས་གནས་མགྱོགས་ཚད་བཞི་སྟེ། Standard, Fast (ཤུགས་ཚད་གཅིག་དམའ་བ། + ལག་ཆས་ཀྱི་དྲན་སྐུལ།) Super Fast (ཤུགས་ཆེ་བ། + འབྲི་རྩོམ་/དྲ་ཚིགས་འཚོལ་ཞིབ་/དྲ་ཚིཊ་ལེན་པའི་ཆེད་དུ་ལག་ཆས་ལ་བཀག་སྡོམ་བྱས་ཡོད།) Ultra (སྡེ་ཚན་གྱི་གྲོས་མོལ་)
- Ultra v1.10 ནས་སྡེ་ཚན་གྱི་གྲོས་བསྡུར་ལ་ཤུགས་སྣོན་བྱེད་པ། འགོ་ཁྲིད་པས་འགན་ཁུར་སྤྲོད་པ། → འཐུས་མི་ཚོས་མཉམ་སྦྲེལ་ཐོག་ལན་འདེབས་བྱེད། → ད་ལྟའི་དཔེ་གཞི་མཐུན་སྒྲིལ་བྱས་པ།
- གཞི་རིམ་ཤུགས་ཚད་ཀྱིས་གློ་བུར་འགོག་ཐུབ། ལག་རྩལ་ཅན་གྱི་ལྡེ་སྒྲོམ་གིས་ཤུགས་ཚད་གཞི་སྒྲིག་བྱེད། སྐྱོན་ཤོར་བའི་ཡན་ལག་རྣམས་བརྗེ་ལེན་དང་ཉམས་གསོ་བྱ་རྒྱུའི་རྗེས་དེད་བྱེད་སྟངས།

## མྱུར་དུ་འགོ་འཛུགས་

ཌི་སི་ཨའི་ཨེགསི་ (DSH) ཨེབ་ལྡེ་ལས་ `dsh-think-speed` ཡང་ན་ `dsh plugin --profile desktop add dsh-think-speed` གཞི་བཙུགས་འབད།
ཕྱོགས་ཀྱི་སྒྲོམ་ནང་ More → Group Discussion ནང་གི་ Ultra size/precision ལྟ་བུའི་ཚད་གཞི་དང་མྱུར་ཚད། མཐོང་བའི་ཆེད་དུ་ reasoning-capable model menu སྒོ་སྒྲིག་བྱེད།
རང་དབང་ཅན་གྱི་གཏན་འབེབས། ཝིན་ཌོ་ (Windows) ནང་གི་ས་གནས་ཀྱི་བོན་ (`~/.bun/bin/bun.exe`) དགོས་མཁོ་ཡོད།

## དགོས་མཁོ་

DeepSeek Harness གྱི་རྩོམ་སྒྲིག་དང་བསམ་ཚུལ་ལ་རྒྱབ་སྐྱོར་བྱེད་པའི་དཔེ་གཞི་ཞིག་ཡིན། རང་ཁོངས་ཀྱི་བོན་ (Local Bun) འདི་རང་དབང་ཅན་གྱི་འཐུས་མིའི་ཆེད་འདེམས་ཐུབ།

## གྲོས་ཆོད།

- Speed selection གིས་ OpenAI service_tier བཏང་མི་ཐུབ། (DSH adapter ནང་དེ་འདྲ་གི་ས་ཞིང་མེད།) Super Fast གྱིས་ལག་ཆས་ལ་བཀག་སྡོམ་བྱེད་སྟབས། ཡིག་སྣོད་ཀློག་སྟངས་དང་ཤེལ་གྱི་བཀའ་རྒྱ་རྣམས་ཕྱིར་ལྡོག་བྱ་དགོས།
- Microqian2th/dsh-codex-effort-slider (MIT) ལས་བསྒྱུར་བ་བྱས་ཡོད།

## ལག་ཁྱེར་དང་ཁེ་དོན།

[MIT]{\ LICENSE}); upstream Microqian2th/dsh-codex-effort-slider ནི་ MIT ཡིན།

---

རྒྱས་བཤད་དང་བརྙན་འཕྲིན། ཡིག་ཆ་ཆ་ཚང་། [རྒྱ་ཡིག་གི་ལྷག་འཕྲོས་ཆ་ཚང་](../../../README.md)

