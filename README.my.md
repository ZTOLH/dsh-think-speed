[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · **မြန်မာဘာသာ** · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH အတွက် တွေးခေါ်မှုနှင့် အမြန်နှုန်း ထိန်းချုပ်ရေး

DeepSeek Harness ၏ မော်ဒယ်ရွေးချယ်ရာတွင် တိုက်ရိုက် ထည့်သွင်းထားသော ChatGPT ပုံစံ တွေးခေါ်မှုအနက်နှင့် အမြန်နှုန်း ထိန်းချုပ်ရေး။ Microqian2th/dsh-codex-effort-slider (MIT) မှ ပြုပြင်ယူထားပြီး တွေးခေါ်မှုခလုတ်လျှောနှင့် DOM တံတားကို ထိန်းသိမ်းကာ တောင်းဆိုချက်များကို တကယ့်ကို ပြောင်းလဲစေသော အမြန်နှုန်းအဆင့်များနှင့် Ultra အုပ်စုဆွေးနွေးမှု ထည့်သွင်းထားသည်။

## အဓိက လုပ်ဆောင်ချက်များ

- တွေးခေါ်မှုခလုတ်လျှောက တရားဝင်မီနူးရှိ reasoning.efforts အရေအတွက်နှင့် defaultEffort ကို ထင်ဟပ်သည်။ မော်ဒယ်တွင် တွေးခေါ်မှုမရှိပါက မည်သည့်အရာမျှ မထိုးသွင်းပါ (fail-open)
- တကယ့်အမြန်နှုန်းအဆင့် ၄ ဆင့်: Standard, Fast (အဆင့်တစ်ဆင့်နိမ့် + tool သတိပေးချက်), Super Fast (အနိမ့်ဆုံးအဆင့် + write/web_search/web_fetch သို့သာ tool ကန့်သတ်), Ultra (အုပ်စုဆွေးနွေးမှု)
- v1.10 မှစ၍ Ultra က အုပ်စုဆွေးနွေးမှုကို မဖြစ်မနေ ကျင့်သုံးသည်: Lead က အခန်းကဏ္ဍ ခွဲဝေ → အဖွဲ့ဝင်များ တပြိုင်နက် ဖြေကြား → လက်ရှိမော်ဒယ် ခြုံငုံသည်။ အဖွဲ့ဝင်မြင်ကွင်းများကို ခေါက်နိုင်သော တွေးခေါ်မှုအတွင်း ထားရှိသည်
- အခြေခံအဆင့်က အဆင့်တက်လှမ်းမှုကို တားဆီးသည်။ ကိုယ်တိုင်ဆွဲလျှင် အမြန်နှုန်း Standard သို့ ပြန်ရသည်။ မအောင်မြင်သော အဖွဲ့ဝင်ကို အစားထိုးပြီး cooldown မှတ်တမ်းတင်ကာ တရားဝင် stream သို့ အရန်ပြောင်းသည်

## အမြန်စတင်ရန်

DSH plugin panel မှ `dsh-think-speed` ကို တပ်ဆင်ပါ သို့မဟုတ် `dsh plugin --profile desktop add dsh-think-speed` ကို သုံးပါ။
တွေးခေါ်မှုပံ့ပိုးသော မော်ဒယ်မီနူးကို ဖွင့်၍ ခလုတ်လျှောနှင့် အမြန်နှုန်းတန်းကို ကြည့်ပါ။ Ultra အရွယ်အစား/တိကျမှုကို ဘေးဘက် More → Group Discussion တွင် သတ်မှတ်ပါ။
အခမဲ့ inference လမ်းကြောင်းအတွက် Windows တွင် ဒေသတွင်း Bun (`~/.bun/bin/bun.exe`) လိုအပ်ပြီး DSH ကို ပြန်မစရာ မလိုပါ။

## စနစ်လိုအပ်ချက်များ

DeepSeek Harness Desktop နှင့် တွေးခေါ်မှုအဆင့်ပံ့ပိုးသော မော်ဒယ်။ အခမဲ့ အဖွဲ့ဝင်လမ်းကြောင်းအတွက် ဒေသတွင်း Bun ရွေးချယ်စရာ။

## မှတ်ချက်များ

- အမြန်နှုန်းရွေးချယ်မှုက OpenAI service_tier ကို မပို့ပါ (DSH adapter တွင် ထို field မရှိပါ)။ Super Fast က tool များကို ကန့်သတ်သဖြင့် ဖိုင်ဖတ်ရန် သို့မဟုတ် shell အမိန့်များအတွက် ပြန်ပြောင်းပါ။
- Microqian2th/dsh-codex-effort-slider (MIT) မှ ပြုပြင်ယူထားသည်။

## လိုင်စင်နှင့် ကျေးဇူးတင်စကား

[MIT](LICENSE)။ upstream Microqian2th/dsh-codex-effort-slider သည် MIT ဖြစ်သည်။

---

အသေးစိတ်၊ ဖန်သားပြင်ဓာတ်ပုံနှင့် နည်းပညာမှတ်ချက်များအတွက် ကြည့်ပါ [အပြည့်အစုံ တရုတ်စာရွက်စာတမ်း](README.md)

