[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — ການສົມເຫດສົມຜົນ ແລະການຄວບຄຸມຄວາມໄວສໍາລັບ DSH

ການຄວບຄຸມຄວາມເລິກໃນການຄິດແລະຄວາມໄວແບບ ChatGPT ທີ່ຖືກຝັງໂດຍກົງໃນ DeepSeek Harness picker model. ຖືກປັບແຕ່ງຈາກ Microqian2th / dsh-codex-effort-slider (MIT), ຮັກສາການສະໄລດ໌ທີ່ມີເຫດຜົນແລະຂົວ DOM ໃນຂະນະທີ່ເພີ່ມລະດັບຄວາມໄວທີ່ປ່ຽນແປງ ຄໍາ ຮ້ອງຂໍຢ່າງແທ້ຈິງບວກກັບການສົນທະນາກຸ່ມ Ultra.

## ຄຸນລັກສະນະ

- Reasoning slider mirror the official menu's reasoning.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open) ການເລື່ອນເຫດຜົນສະທ້ອນໃຫ້ເຫັນເຖິງເຫດຜົນຂອງເມນູທາງການ
- ສີ່ລະດັບຄວາມໄວທີ່ແທ້ຈິງ: ມາດຕະຖານ, ໄວ (ຫນຶ່ງຄວາມພະຍາຍາມຕ່ໍາ + ເຄື່ອງມືເຕືອນ), Super Fast (ຄວາມພະຍາຍາມຕ່ ໍາ ສຸດ + ເຄື່ອງມືຖືກ ຈໍາ ກັດໃນການຂຽນ / web_search / web_fetch), Ultra (ການສົນທະນາກຸ່ມ)
- ນັບຕັ້ງແຕ່ເວີຊັນ 1.10 Ultra ໄດ້ບັງຄັບໃຫ້ມີການປຶກສາຫາລືໃນກຸ່ມ: ການນໍາພາໄດ້ມອບບົດບາດ → ສະມາຊິກຕອບສະ ຫນອງ ຄຽງຄູ່ → ຮູບແບບປະຈຸບັນສັງລວມ; ຄວາມຄິດເຫັນຂອງສະມາຊິກຍັງຄົງຢູ່ໃນເຫດຜົນທີ່ສາມາດເຊື່ອມໂຍງກັນໄດ້
- ຄວາມພະຍາຍາມພື້ນຖານປ້ອງກັນບໍ່ໃຫ້ເກີດຄວາມລົ້ມເຫຼວ; ການດຶງດູດເລື່ອນແບບມືຖືເຮັດໃຫ້ຄວາມໄວກັບມາດຕະຖານ; ສະມາຊິກທີ່ລົ້ມເຫລວຖືກທົດແທນແລະຕິດຕາມການເຢັນລົງ, ກັບຄືນສູ່ກະແສທາງການ

## ເລີ່ມຕົ້ນໄວ

ຕິດຕັ້ງ `dsh-think-speed` ຈາກ DSH plugin panel ຫຼື `dsh plugin --profile desktop add dsh-think-speed`.
ເປີດເມນູແບບທີ່ມີຄວາມສາມາດໃນການໂຕ້ຖຽງເພື່ອເບິ່ງແຖວເລື່ອນແລະຄວາມໄວ; ຕັ້ງຄ່າຂະ ຫນາດ / ຄວາມແມ່ນຍໍາ Ultra ພາຍໃຕ້ແຖບຂ້າງເພີ່ມເຕີມ → ການສົນທະນາກຸ່ມ.
ເສັ້ນທາງ inference ຟຣີຕ້ອງການ Bun ທ້ອງຖິ່ນໃນ Windows (`~/.bun/bin/bun.exe`), ໂດຍບໍ່ຕ້ອງເລີ່ມຕົ້ນ ໃຫມ່ DSH.

## ຄວາມຕ້ອງການ

DeepSeek Harness desktop ແລະຮູບແບບສະ ຫນັບ ສະ ຫນູນ ຄວາມພະຍາຍາມໃນການໂຕ້ຖຽງ; Bun ທ້ອງຖິ່ນເປັນທາງເລືອກ ສໍາ ລັບເສັ້ນທາງສະມາຊິກຟຣີ.

## ບັນທຶກ

- ການຄັດເລືອກຄວາມໄວບໍ່ໄດ້ສົ່ງ OpenAI service_tier (ຕົວປັບ DSH ບໍ່ມີພາກສະ ຫນາມ ດັ່ງກ່າວ); Super Fast ຈໍາ ກັດເຄື່ອງມື, ສະນັ້ນປ່ຽນກັບຄືນໄປບ່ອນ ສໍາ ລັບການອ່ານເອກະສານຫລື ຄໍາ ສັ່ງ shell.
- ຖືກດັດແປງຈາກ Microqian2th/dsh-codex-effort-slider (MIT).

## ໃບອະນຸຍາດ & ກູ້ຢືມ

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ແມ່ນ MIT.

---

ສໍາລັບລາຍລະອຽດເພີ່ມເຕີມ, ຮູບພາບຈໍແລະເອກະສານທີ່ເຕັມໄປດ້ວຍ, ເບິ່ງ [README ຈີນທີ່ງ່າຍດາຍເຕັມ](../../../README.md)

