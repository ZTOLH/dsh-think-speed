[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — profundidad y velocidad de razonamiento para DSH

Controles de «profundidad + velocidad» al estilo ChatGPT directamente en el selector de modelos de DeepSeek Harness. Adaptado de Microqian2th/dsh-codex-effort-slider (MIT): conserva el deslizador y el puente DOM, y añade niveles de velocidad que sí afectan a la petición más el debate grupal Ultra.

## Funciones principales

- El deslizador replica exactamente reasoning.efforts y defaultEffort del menú oficial; no se inyecta si el modelo no razona (fail-open)
- Cuatro niveles reales: Estándar, Rápido (un nivel menos + avisos de herramientas), Súper rápido (mínimo + solo write/web_search/web_fetch), Ultra (debate grupal)
- Desde v1.10 Ultra impone el debate: Lead reparte tareas → miembros responden en paralelo → el modelo actual sintetiza; las opiniones quedan en el razonamiento plegable
- Nivel base evita el descenso acumulativo; arrastrar a mano vuelve a Estándar; sustitución y enfriamiento de miembros fallidos y retorno al flujo oficial

## Inicio rápido

Instala `dsh-think-speed` desde el panel de plugins de DSH o con `dsh plugin --profile desktop add dsh-think-speed`.
Abre el menú de un modelo con razonamiento para ver el deslizador y la fila de velocidad; configura Ultra en barra lateral → Más → Debate grupal.
El carril gratuito requiere Bun local en Windows (`~/.bun/bin/bun.exe`), sin reiniciar DSH.

## Requisitos

DeepSeek Harness escritorio y un modelo con niveles de razonamiento; Bun local opcional para el carril gratuito.

## Notas

- La velocidad no envía OpenAI service_tier (el adaptador de DSH no tiene ese campo); Súper rápido recorta herramientas, vuelve a Estándar/Rápido para leer archivos o ejecutar comandos.
- Adaptado de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia y créditos

[MIT](LICENSE); el proyecto original Microqian2th/dsh-codex-effort-slider es MIT.

---

Para detalles completos, capturas y notas técnicas, consulte [Documentación completa en chino](README.md)
