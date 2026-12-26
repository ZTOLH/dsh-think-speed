[简体中文](README.md) · [English](README.en.md) · **한국어** · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH 사고 정도 및 속도 플러그인

ChatGPT 같은 '사고 정도 + 속도' 컨트롤을 DeepSeek Harness 모델 선택기에 직접 붙입니다. Microqian2th/dsh-codex-effort-slider(MIT)를 기반으로 추론 등급 슬라이더와 DOM 브리지를 유지하고, 요청에 실제로 영향을 주는 속도 등급과 Ultra 그룹 토론을 추가했습니다.

## 주요 기능

- 추론 슬라이더가 공식 메뉴의 reasoning.efforts 개수와 defaultEffort를 그대로 반영, 추론 미지원 모델에는 주입하지 않음(fail-open)
- 속도 4단계가 실제 동작: 표준, 빠름(한 단계 낮춤+도구 알림), 초고속(최저 등급+write/web_search/web_fetch만 허용), Ultra(그룹 토론)
- v1.10부터 Ultra는 강제 그룹 토론: Lead 분업 → 구성원 병렬 답변 → 현재 모델 종합, 의견은 접을 수 있는 사고 과정에 보관
- 기준 등급으로 연속 강등 방지, 수동 슬라이더 조절 시 표준으로 복귀, 실패 구성원 대체·쿨다운 및 공식 스트림 폴백

## 빠른 시작

DSH 플러그인 패널에서 `dsh-think-speed` 설치 또는 `dsh plugin --profile desktop add dsh-think-speed` 실행.
추론 지원 모델 메뉴에서 슬라이더와 속도 행이 표시됩니다. Ultra 인원/정밀도는 사이드바 '더보기 → 그룹 토론'에서 설정.
무료 추론 채널에는 로컬 Bun 필요(Windows: `~/.bun/bin/bun.exe`, DSH 재시작 불필요).

## 시스템 요구 사항

DeepSeek Harness 데스크톱 및 추론 등급 지원 모델, 무료 구성원 채널 선택 시 로컬 Bun.

## 참고 사항

- 속도 선택은 OpenAI service_tier를 보내지 않습니다(DSH 어댑터에 필드 없음). 초고속은 도구 표를 제한하므로 파일 읽기·명령 실행 시 표준/빠름으로 전환하세요.
- Microqian2th/dsh-codex-effort-slider(MIT) 기반 개작.

## 라이선스 및 출처

[MIT](LICENSE); 상위 Microqian2th/dsh-codex-effort-slider는 MIT.

---

자세한 내용, 스크린샷 및 기술 설명은 [전체 중국어 문서](README.md)
