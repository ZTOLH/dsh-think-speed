[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · **Français** · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — profondeur et vitesse de réflexion pour DSH

Contrôles « profondeur + vitesse » façon ChatGPT directement dans le sélecteur de modèles de DeepSeek Harness. Adapté de Microqian2th/dsh-codex-effort-slider (MIT) : conserve le curseur et le pont DOM, ajoute des niveaux de vitesse qui modifient réellement la requête ainsi que le débat de groupe Ultra.

## Fonctionnalités principales

- Le curseur reprend exactement reasoning.efforts et defaultEffort du menu officiel ; non injecté si le modèle ne raisonne pas (fail-open)
- Quatre niveaux effectifs : Standard, Rapide (un cran en moins + rappels d'outils), Très rapide (minimum + uniquement write/web_search/web_fetch), Ultra (débat de groupe)
- Depuis v1.10, Ultra impose le débat : Lead répartit les rôles → membres en parallèle → le modèle actuel synthétise ; avis rangés dans le raisonnement dépliable
- Niveau de référence anti-descende ; glisser manuellement revient à Standard ; remplacement et refroidissement des membres en échec, repli sur le flux officiel

## Démarrage rapide

Installez `dsh-think-speed` depuis le panneau d'extensions DSH ou `dsh plugin --profile desktop add dsh-think-speed`.
Ouvrez le menu d'un modèle avec raisonnement pour voir le curseur et la ligne de vitesse ; réglez Ultra dans Barre latérale → Plus → Débat de groupe.
La voie gratuite nécessite Bun en local sous Windows (`~/.bun/bin/bun.exe`), sans redémarrer DSH.

## Prérequis

DeepSeek Harness desktop avec un modèle gérant les efforts de raisonnement ; Bun local optionnel pour la voie gratuite.

## Notes

- La vitesse n'envoie pas OpenAI service_tier (absent de l'adaptateur DSH) ; Très rapide restreint les outils, revenez à Standard/Rapide pour lire des fichiers ou lancer des commandes.
- Adapté de Microqian2th/dsh-codex-effort-slider (MIT).

## Licence et crédits

[MIT](../../../LICENSE) ; l'amont Microqian2th/dsh-codex-effort-slider est MIT.

---

Pour tous les détails, captures et notes techniques, voir [Documentation complète en chinois](../../../README.md)
