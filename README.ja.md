[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · **日本語** · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH 思考度・速度プラグイン

ChatGPT 風の「思考度＋速度」コントロールを DeepSeek Harness のモデル選択器に直接組み込みます。Microqian2th/dsh-codex-effort-slider(MIT) をベースに推論レベルスライダーと DOM ブリッジを残し、リクエストに実際に効く速度等級と Ultra グループ討論を追加しました。

## 主な機能

- 推論スライダーは公式メニューの reasoning.efforts 数と defaultEffort をそのまま複製、推論非対応モデルでは注入しない(fail-open)
- 速度4段階が実効: 標準 / 高速(1段下げ＋ツール提醒) / 超高速(最低段＋write・web_search・web_fetch のみ) / Ultra(グループ討論)
- v1.10 以降 Ultra は強制グループ討論: Lead が分業 → メンバー並列回答 → 現在モデルが統合、各意見は折りたたみ可能な思考過程に収納
- 基準等級で段階の暴走を防止、手動ドラッグで標準へ復帰、失敗メンバーの補填・クールダウンと公式ストリームへのフォールバック

## クイックスタート

DSH プラグインパネルで `dsh-think-speed` をインストール、または `dsh plugin --profile desktop add dsh-think-speed`。
推論対応モデルのメニューでスライダーと速度行が表示されます。Ultra の人数・精度はサイドバー「その他 → グループ討論」で設定。
無料推論レーンにはローカル Bun が必要(Windows: `~/.bun/bin/bun.exe`、DSH 再起動不要)。

## 動作環境

推論レベル対応モデルがある DeepSeek Harness デスクトップ版。無料メンバー用にローカル Bun は任意。

## 注意事項

- 速度選択は OpenAI の service_tier を送信しません(DSH アダプタに当該フィールドなし)。超高速はツール表を制限するため、ファイル読取・コマンド実行時は標準/高速へ戻してください。
- Microqian2th/dsh-codex-effort-slider(MIT) の改作。

## ライセンス・クレジット

[MIT](LICENSE); 上流 Microqian2th/dsh-codex-effort-slider は MIT。

---

詳細・スクリーンショット・技術情報は [完全な中国語ドキュメント](README.md)
