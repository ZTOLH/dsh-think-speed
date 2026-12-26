[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · **Ελληνικά** · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Έλεγχος συλλογισμού και ταχύτητας για DSH

Έλεγχος βάθους σκέψης και ταχύτητας σε στυλ ChatGPT, ενσωματωμένος απευθείας στον επιλογέα μοντέλων του DeepSeek Harness. Προσαρμοσμένο από το Microqian2th/dsh-codex-effort-slider (MIT), διατηρώντας τον ρυθμιστή συλλογισμού και τη γέφυρα DOM, με επίπεδα ταχύτητας που αλλάζουν πραγματικά τα αιτήματα και ομαδική συζήτηση Ultra.

## Κύρια χαρακτηριστικά

- Ο ρυθμιστής συλλογισμού αντικατοπτρίζει τον αριθμό reasoning.efforts και το defaultEffort του επίσημου μενού· χωρίς εισαγωγή όταν το μοντέλο δεν συλλογίζεται (fail-open)
- Τέσσερα πραγματικά επίπεδα ταχύτητας: Standard, Fast (ένα επίπεδο χαμηλότερο + υπενθυμίσεις εργαλείων), Super Fast (χαμηλότερο επίπεδο + εργαλεία περιορισμένα σε write/web_search/web_fetch), Ultra (ομαδική συζήτηση)
- Από την v1.10 το Ultra επιβάλλει ομαδική συζήτηση: ο Lead αναθέτει ρόλους → τα μέλη απαντούν παράλληλα → το τρέχον μοντέλο συνθέτει· οι όψεις μελών μένουν σε αναδιπλούμενο συλλογισμό
- Το βασικό επίπεδο αποτρέπει την κλιμάκωση· η χειροκίνητη σύρση επαναφέρει την ταχύτητα σε Standard· τα αποτυχημένα μέλη αντικαθίστανται με παρακολούθηση cooldown και εφεδρεία στην επίσημη ροή

## Γρήγορη εκκίνηση

Εγκαταστήστε το `dsh-think-speed` από τον πίνακα plugin του DSH ή `dsh plugin --profile desktop add dsh-think-speed`.
Ανοίξτε το μενού ενός μοντέλου με υποστήριξη συλλογισμού για να δείτε τον ρυθμιστή και τη γραμμή ταχύτητας· ρυθμίστε μέγεθος/ακρίβεια Ultra από την πλαϊνή μπάρα Περισσότερα → Ομαδική Συζήτηση.
Η δωρεάν ροή συμπερασμού απαιτεί τοπικό Bun στα Windows (`~/.bun/bin/bun.exe`), χωρίς επανεκκίνηση του DSH.

## Απαιτήσεις συστήματος

DeepSeek Harness Desktop και μοντέλο με υποστήριξη έντασης συλλογισμού· τοπικό Bun προαιρετικό για δωρεάν ροή μελών.

## Σημειώσεις

- Η επιλογή ταχύτητας δεν στέλνει OpenAI service_tier (ο προσαρμογέας DSH δεν έχει αυτό το πεδίο)· το Super Fast περιορίζει εργαλεία, οπότε επιστρέψτε πίσω για ανάγνωση αρχείων ή εντολές κελύφους.
- Προσαρμοσμένο από το Microqian2th/dsh-codex-effort-slider (MIT).

## Άδεια και ευχαριστίες

[MIT](LICENSE)· το upstream Microqian2th/dsh-codex-effort-slider είναι MIT.

---

Για όλες τις λεπτομέρειες, στιγμιότυπα και τεχνικές σημειώσεις, δείτε [Πλήρης τεκμηρίωση στα κινεζικά](README.md)

